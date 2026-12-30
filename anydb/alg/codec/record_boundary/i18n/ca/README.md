# Escaneig de límits de registres entre blocs

Localitza registres complets dins de qualsevol flux de bytes fragmentat. L'escàner conserva l'estat d'inici de camp, de citació i d'escapament, sense emmagatzemar la entrada ni reservar memòria. És adequat per llegir text delimitat bloc a bloc o per enviar registres codificats línia per línia.

## Ús

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` rep successivament el delimitador, el caràcter de citació i el caràcter d'escapament. Només les citacions al començament d'un camp activen el mode de citació. Si el caràcter de citació i el d'escapament són el mateix, dues citacions consecutives indiquen una citació literal. Això es detecta correctament encara que aquests dos bytes pertanyin a blocs de dades diferents. `Scanner::text` omet el byte que segueix un caràcter d'escapament.

`feed` només accepta la part que encara no s'ha escanejat. La longitud retornada es calcula des de l'inici del fragment actual i inclou el salt de línia final. Quan s'arriba a un límit, l'estat es reinicia automàticament i el fragment restant es pot continuar passant. `None` indica que el bloc actual s'ha esgotat; l'estat es conserva per al bloc següent. Per descartar el registre actual, crida `reset`.

`split` pren directament els registres del búfer complet, conservant el final de línia i l'últim fragment que no té cap salt de línia. Només divideix els límits. Si, al final de la entrada, s'accepten citacions incompletes i com s'informa dels errors de camp ho decideix el parser de nivell superior.
