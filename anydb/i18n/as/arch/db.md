# সম্পৰ্কীয় তথ্যভঁৰাল স্তৰ

অবজেক্ট ষ্ট'ৰেজ স্তৰৰ ওপৰত, PostgreSQL-ৰ সৈতে স্বাভাভিক সমাঙ্গ্য বিতৰণ সম্পৰ্কীয় তথ্যভঁৰাল নিৰ্মাণ কৰা হৈছে, য'ত একক মেচিনৰ হালকাতক আৰু অনুভূমিক সম্প্ৰসাৰণ ক্ষমতাৰ সমন্বয় ৰখা হৈছে।

## PostgreSQL-ৰ সৈতে সমাঙ্গ্য

- স্বাভাভিক প্ৰ'ট'ক'ল আৰু ইক'ছাষ্ট'ৰ সমাঙ্গ্য:

  PostgreSQL ৰ ৰাইন প্ৰ'ট'ক'লৰ সৈতে প্ৰতিয় সমাঙ্গ্য, `psql` আৰু বিভিন্ন ভাষাৰ বিদ্যমান ড্ৰাইভাৰেৰে সমস্যা-বিহীন সংযোগ সম্ভৱ, পৰীক্ষামূলক ক'ড পুনৰ্লেখাৰ প্ৰয়োজন নাই।

  সম্পূৰ্ণ লেনদেন, চৰ্চা অনুকূলীকৰণ, অনলাইন তালিকা পৰিৱৰ্তন আৰু ল'জিকেল ক'পী সাপ'ৰ্ট; স্বতন্ত্ৰ প্ৰাথমিক তথ্যভঁৰাল হিচাপে চলাটোৰ বাহিৰা, বিদ্যমান PostgreSQL ল'জিকেল ক'পী ষ্ট্ৰিমৰ গ্ৰাহক হৈ পিছ-মিলন, কেৱল-পঢ়া বিভাজন বা সমন্বয় পৰিচালনাত ব্যৱহাৰ কৰিব পৰা যায়।

- বক্স-ওপেনতৈয়াৰ অভ্যন্তৰীণ প্লাগ-ইন:

  আমি Rust-ত তলত উল্লেখ কৰা সাধাৰণ PostgreSQL প্লাগ-ইনসমূহ পুনৰ্লেখ কৰি ইয়াক ইঞ্জিনৰ ভিতৰত নিত্যভাৱে সোঁতাই দিছোঁ, বাহিৰীয় গতিশীল লাইব্ৰেৰী ইন'ষ্টল কৰাৰ প্ৰয়োজন নাই, `CREATE EXTENSION` চলালেই সকলো কৰা যায়:

  - [pgvector](https://github.com/pgvector/pgvector): ভেক্টৰ ষ্ট'ৰেজ আৰু সদৰ্যতা অনুসন্ধান, এজেন্ট স্মৃতি আৰু অৰ্থগত অনুসন্ধানৰ বাবে।
  - [pg_cron](https://github.com/citusdata/pg_cron): তথ্যভঁৰালৰ অভ্যন্তৰীণ নিৰ্ধাৰিত কালীন কাম, প্ৰমাণিক Cron সংকেতৰে নিয়মিত SQL চলাই।
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): ত্ৰিপদ-নিৰ্ভৰকৰ টেক্সট অস্পষ্ট মেলা আৰু সদৰ্যতা অনুসন্ধান।
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): হেছ, এনক্ৰিপশ্যন আৰু পছৱৰ্ড সাৰাংশাদিৰ প্ৰচলিত এনক্ৰিপশ্যন-ডিক'ডং ফাংক্ষ্যন।
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): বিভিন্ন প্ৰমাণিক ৰূপৰ গ্ল'বেল একমাত্ৰ চিহ্ন UUID উৎপন্ন কৰা।
  - [citext](https://www.postgresql.org/docs/current/citext.html): ডকা-আদাৰ উপেক্ষা কৰা স্ট্ৰিং প্ৰকৰ, সাধাৰণতে ইমেইল আৰু ব্যৱহাৰকাৰী নামত ব্যৱহাৰ হয়।
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): বহুভাষিক অক্ষৰৰ সপোচ চিহ্ন আঁতৰোৱা, একক অনুসন্ধানৰ সুবিধাৰ বাবে।
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): স্ট্ৰিং সম্পাদনা দূৰত্ব আৰু উচ্চাৰণৰ নিকটত্ব গণনা।
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): একক ক'লামত হালকাত কি-ভেলু জোৰা সংগ্ৰহ ষ্ট'ৰেজ।

  প্ৰতিয়, ইঞ্জিনটোৱে চীনা আৰু বহুভাষিক পূৰ্ণ-টেক্সট অনুসন্ধান স্বাভাভিক সমাৰ্থন কৰে, আৰু একে সময়তে স্বাভাভিক C সম্প্ৰসাৰণ সমাঙ্গ্য স্তৰ প্ৰদান কৰে, প্ৰয়োজন অনুসৰি বাহিৰীয় PostgreSQL প্লাগ-ইন ল'ড কৰিব পাৰি।

## অবজেক্ট ষ্ট'ৰেজৰ ওপৰত নিৰ্মিত কি-ভেলু ইঞ্জিন

- অবজেক্ট ষ্ট'ৰেজৰ দিশত কেন্দ্ৰীকৃত বিতৰণ ইঞ্জিন (সংগত [SlateDB](https://github.com/slatedb/slatedb) চাওক):

  পৰম্পৰগত তথ্যভঁৰালে তালিকা আৰু ইণ্ডেক্স প্ৰতিয় ঠিক ল'কাচ ফাইলত লিখি, একক মেচিনৰ ক্ষমতা আৰু ফাইল হেন্ডেলৰ সংখ্যাত সীমাবদ্ধ।

  AnyDB-ই [SlateDB](https://github.com/slatedb/slatedb) ৰ ধাৰণা লৈ, বিতৰণ LSM ইঞ্জিন প্ৰতিয় ঠিক অবজেক্ট ষ্ট'ৰেজ স্তৰৰ ওপৰত নিৰ্মাণ কৰে: লিখন আগতে পূৰ্ব-লিখন লগত পৰে, ডাটা ঢাল খোৱাৰ পিছত অপৰিবৰ্তনীয় ক্ৰমবিন্দু ডাটা ফাইল আৰু সংস্কৰণ তালিকা গঠিত হয়, সকলো অবজেক্ট ষ্ট'ৰেজ স্তৰত জমা হয়।

  পৰম্পৰগত ত্ৰি-প্ৰতিলিপি বিতৰণ তথ্যভঁৰাল (ডাটা তিনি প্ৰতিলিপিত ৰখা, তিনিখন প্ৰতিলিপিয়ে প্ৰতিটোৱে দ্বৈত মিলনি) তুলনা কৰিলে, অবজেক্ট ষ্ট'ৰেজ স্তৰত প্ৰতিয় ঠিক ৰখাত স্বাভাভিককৈ ক্ষতি-সংশোধন কোড আৰু স্বচ্ছ সংকোচনৰ সুবিধা পোৱা যায়, হাৰ্ডড্ৰাইভ ব্যৱহাৰ আধাৰতকৈ বেছি সঞ্চয় হয়, আৰু বহু-প্ৰতিলিপি দ্বৈত মিলনৰ লগত সৃষ্টি হোৱা অতিৰিক্ত লিখন আৰু গণন ক্ষমতাৰ অপচয়ৰো সমাধান হয়।

  বেকগ্ৰাউণ্ড ডাটা ফাইল মিলনি আৰু ৰেব্বাচ ৰিক'ভাৰি কেৱল এবাৰ চলাই হ'ব, ইয়াক স্বতন্ত্ৰ প্ৰক্ৰিয়া `anydb-compactd` লৈ বিভক্ত কৰি সস্তা মেচিনত অ-চক্ৰীয়ভাৱে সম্পূৰ্ণ কৰিব পাৰি, অনলাইন চৰ্চাৰ CPU আৰু ডিস্ক বান্ধৱা দখল নকৰে।

- অবজেক্ট ষ্ট'ৰেজ আৰু তথ্যভঁৰাল ইঞ্জিনৰ সংযোজন, দূৰবাঞ্চলীয়া কলৰ খৰচ পৰিহাৰ:

  বজাৰত সাধাৰণতে পোৱা "তথ্যভঁৰাল + ক্লাউড অবজেক্ট ষ্ট'ৰেজ" সমাধানত, প্ৰতিটো লগ ঢাল খোৱা বা ঠাণ্ডা ডাটা উৎসলৈ উভতি যাওতে HTTPS-ৰ জৰিয়তে বাহিৰীয় S3 সেৱা কল কৰিব লগা হয়, ডমেইন বিশ্লেষণ, এনক্ৰিপশ্যন হেণ্ডশেক, ছিগনেচাৰ প্ৰমাণীকৰণ আৰু গ'টওৱে ফ'ৱাৰ্ডিংৰ জৰিয়তে যায়, এটা প্ৰতিবেদনত সাধাৰণতে 10 লৈ 50 মিলিছেকেণ্ড লাগে, দীঘল-পুৱাৰ ক্ষেত্ৰত সাধাৰণতে 50 লৈ 150 মিলিছেকেণ্ডৰো ওপৰ চাপে, উচ্চ-ফ্ৰিকোৱেন্সী লিখনৰ পৰা দৃশ্যমান এণ্ডপয়েণ্ট কল বিল উত্থিত হয়।

  AnyDB-ই অবজেক্ট ষ্ট'ৰেজ আৰু তথ্যভঁৰাল ইঞ্জিনক এটা প্ৰণালীত এলগৈ কৰি, বাহিৰীয় S3 গ'টওৱে চেইন সম্পূৰ্ণকৈ যাকাত কৰি পেলায়:

  একক মেচিন বা সংৰক্ষণ-গণনা সংমিশ্ৰণ নি'ডত, তথ্যভঁৰাল ইঞ্জিনে একেটা প্ৰক্ৰিয়াৰ ভিতৰতে অবজেক্ট ষ্ট'ৰেজ স্তৰক প্ৰতিয় ঠিক কল কৰে, শূন্য নেটৱাৰ্ক ছিৰিয়ালাইজেছ্যন খৰচ, প্ৰতিয় ঠিক ল'কাচ NVMe পঢ়া-লিখন, এটা ৰাউণ্ড-ট্ৰিপ 0.1 লৈ 0.5 মিলিছেকেণ্ড মানৰ।

  বহু-নি'ড ক্লাষ্টাৰত, যন্ত্ৰ-পৰৱৰ্তী পঢ়া-লিখনতো, নি'ডৰ মাজত হালকাত QUIC বাইনাৰী দীৰ্ঘ সংযোগ প্ৰতিয় ঠিক ক্ৰমযোগ যোগাযোগ (আন্তৰীয়া নেটৱাৰ্কত স্বাভাভিককৈ এনক্ৰিপশ্যন-ৰহিত প্ৰতিয় ঠিক প্ৰেৰণ + CRC32C পৰীক্ষা, পাব্লিক নেটৰ মাজত প্ৰয়োজন অনুসৰি দ্বিমুখী TLS এনক্ৰিপশ্যন প্ৰমাণীকৰণ চালু), ল'কাচ এৰিয়া নেটৱাৰ্কত ৰাউণ্ড-ট্ৰিপ সাধাৰণতে 0.5 লৈ 2 মিলিছেকেণ্ড পৰ্যায়ৰ।

  সমগ্ৰ গণনা অনুসৰি, বাহিৰীয় ক্লাউড অবজেক্ট ষ্ট'ৰেজ আৰ্কিটেক্টাৰৰ তুলনাত, AnyDB-ই লেনদেন লগ সমকালীন ঢাল খোৱা আৰু ঠাণ্ডা চৰ্চা উৎসলৈ উভতি যাওঁগৈ এই দুটা প্ৰধান পথত বিলম্ব সাধাৰণতে 10 লৈ 50 গুণ হ্ৰাস পায় (ডেজাৰ্থাৰ মিলিছেকেণ্ডৰ পৰা আধা-মিলিছেকেণ্ড বা 1 লৈ 2 মিলিছেকেণ্ডলৈ), একে সময়তে বাহিৰীয় অবজেক্ট ষ্ট'ৰেজৰ প্ৰতি-প্ৰতিবেদন খৰচ সম্পূৰ্ণকৈ পৰিহাৰ হয়।

  8-ক'ৰ YCSB বেনচমাৰক পৰীক্ষামূলক পৰিসংখ্যাত, এণ্ড-টু-এণ্ড SQL প'ইণ্ট চাৰ্চৰ মধ্যস্থান বিলম্ব প্ৰায় 0.13 মিলিছেকেণ্ড, পঢ়া-লিখন মিশ্ৰিত বোজৰ মধ্যস্থান বিলম্ব প্ৰায় 0.86 মিলিছেকেণ্ড, সামগ্ৰিক প্ৰতিক্ৰিয়া ল'কাচ তথ্যভঁৰালৰ স্তৰৰ ওচৰত।

## দু-স্তৰীয় মিশ্ৰিত ক'শ আৰু প্ৰয়োজন অনুসৰি ঠাণ্ডা পঢ়া

- মেমেৰী + ল'কাচ ডিস্ক দু-স্তৰীয় মিশ্ৰিত ক'শ (সংগত [foyer](https://github.com/foyer-rs/foyer) চাওক):

  অবজেক্ট ষ্ট'ৰেজৰ কম খৰচ আৰু অসীম ধাৰণক্ষমতা ৰখাৰ লগতে, ল'কাচ তথ্যভঁৰালৰ দৰে কম বিলম্বো পোৱাৰ বাবে, ইঞ্জিনে [foyer](https://github.com/foyer-rs/foyer)ৰ ধাৰণা লৈ প্ৰতি-ক'ৰ ল'ক-বিহীন দু-স্তৰীয় মিশ্ৰিত ক'শ প্ৰয়োগ কৰিছে।

  প্ৰথম স্তৰত মেমেৰীত `S3-FIFO` ক'শ ব্যৱহাৰ হয়, দ্বিতীয় স্তৰত ল'কাচ NVMe ক্ষেত্ৰ ডিস্ক ক'শ ব্যৱহাৰ হয়, আৰু ফ্ৰিকোৱেন্সী ফিল্টাৰৰ জৰিয়তে কেৱল পুনৰাবৃত্তি-প্ৰৱেশ হোৱা গৰম ডাটা ব্লককে ডিস্কলৈ যাবলৈ দি, অনিয়ন্ত্ৰিত দীৰ্ঘ তালিকা স্কেনে গৰম ক'শ ভৰাই দিয়াৰ পৰা সংৰক্ষণ কৰে।

  একেটা ডাটা ব্লকৰ সমান্তৰ উৎসলৈ উভতি যাওঁগৈ প্ৰতিবেদনসমূহ স্বাভাভিককৈ মিলি পুনৰাবৃত্তি আঁতৰোৱা হয়, গৰম বিন্দু অকার্যকৰ হৈ ক'শ ব্ৰিচ হোৱাৰ পৰা সংৰক্ষণ কৰে।

- সুপ্তি-পৰ্যায়ে প্ৰয়োজন অনুসৰি ঠাণ্ডা পঢ়া:

  ঠাণ্ডা চৰ্চা ক'শত মিল নাপালে, গোটেই ডাটা ফাইল ডাউনল'ড কৰাৰ প্ৰয়োজন নাই।

  প'ইণ্ট চাৰ্চে স্বাভাভিক 16 KB ডাটা ব্লকত (পৰিৱৰ্তনযোগ্য 4 KB লৈ 64 KB) সূক্ষ্ম পৰিসৰত টানে, ঠাণ্ডা ফাইলৰ শেষ অংশ প্ৰথমবাৰ পঢ়াত 64 KB ত একেটা মিলিত টানে ইণ্ডেক্স আৰু ফিল্টাৰ উভতি আনে।

  পৰিসৰ স্কেনে পাৰ্শ্ববৰ্তী ব্লকসমূহ স্বাভাভিককৈ একেটা সৰ্বোচ্চ 1 MB ৰ ক্ৰমবিন্দু পঢ়াত মিলাই, ঠাণ্ডা আৰম্ভ বিলম্ব আৰু ক্ৰমিক পৰিবহণ ক্ষমতা উভয়ৰ সমন্বয় ৰখে।

## অ-অৱস্থা-নিৰ্ভৰ গণনা আৰু স্থায়িত্ব নিশ্চিতকৰণ

- গণনা স্তৰটো অৱস্থাহীন—যিকোনো সময়তে স্কেল আপ-ডাউন কৰিব পাৰি, ব্যৰ্থ হ’লেও কোনো বোজা নাই:

  সংযোগ আৰু কুৱেৰী নিৰ্বাহৰ দায়িত্বত থকা SQL গেটৱেটি সম্পূৰ্ণ অৱস্থাহীন; স্থানীয়ভাৱে কোনো স্থায়ী তথ্য সংৰক্ষণ নকৰে, ট্ৰেফিক অনুসৰি যিকোনো সময়তে ন’ড বৃদ্ধি বা হ্ৰাস কৰিব পাৰি।

  শ্বাৰ্ডৰ ৰিড-ৰাইট বহন কৰা কী-ভেলু গণনা ন’ডসমূহেও কৰ্তৃত্বসম্পন্ন তথ্য সংৰক্ষণৰ বাবে স্থানীয় ডিস্কৰ ওপৰত নিৰ্ভৰ নকৰে: মেম’ৰি ৰাইট বাফাৰ, দু-স্তৰীয় কেছ—এইবোৰ কেৱল যিকোনো সময়তে পেলাই দিব পৰা ত্বৰক স্তৰহে; ন’ডসমূহে কেৱল লীজযুক্ত একচেটিয়া অধিকাৰৰ জৰিয়তে শ্বাৰ্ডসমূহৰ সেৱা প্ৰদান কৰে।

  যিকোনো গণনা ন’ডৰ অপ্ৰত্যাশিত বিদ্যুৎ বিচ্ছেদ, কিল কৰা বা পোনপটীয়াকৈ অফলাইন কৰা হ’লেও মানুহে উদ্ধাৰ কৰা বা স্থানীয় ডিস্কৰ তথ্য কপি কৰাৰ প্ৰয়োজন নহয়।

  পুৰণি ন’ডৰ লীজৰ সময়সীমা পূৰণ হ’লে (ডিফ’ল্ট 15 ছেকেণ্ড, প্ৰয়োজন অনুসৰি কনফিগাৰ কৰিব পাৰি) বা সক্ৰিয়ভাৱে বন্ধ কৰি হস্তান্তৰ সম্পন্ন হ’লে, ক্লাষ্টাৰৰ আন ন’ডসমূহে স্বয়ংক্ৰিয়ভাৱে শ্বাৰ্ডসমূহ গ্ৰহণ কৰে: প্ৰথমে অবজেক্ট ষ্ট’ৰেজ স্তৰত যুগ-সংখ্যা এটমিকভাৱে বৃদ্ধি কৰি এটা বাধা স্থাপন কৰি পুৰণি ন’ডৰ সম্ভৱতঃ বাকী থকা বিলম্বিত ৰাইটসমূহ পোনপটীয়াকৈ নাকচ কৰা হয়, যাতে ব্ৰেইন-স্প্লিট নহয়; তাৰ পিছত অবজেক্ট ষ্ট’ৰেজৰ পৰা শেহতীয়া তালিকা পঢ়ি ডিস্কলৈ ফ্লাশ নকৰা লগসমূহ পুনৰ নিৰ্বাহ কৰিলেই সেৱা দ্ৰুতগতিত পুনৰুদ্ধাৰ হয়।

- স্থায়ীকৰণৰ নিশ্চয়তা (কমিট কৰা ট্ৰানজেকচনৰ কোনো ক্ষতি নহয়):

  ৰিলেচনেল ডেটাবেছৰ সকলো ট্ৰানজেকচন কমিট—সেয়া একক শ্বাৰ্ডৰ হওক বা ক্ৰছ-শ্বাৰ্ডৰ হওক—বাধ্যতামূলকভাৱে ছিংক্ৰনাছ গ্ৰুপ কমিট পাথৰে পাৰ হয়: একাধিক সমকালীন ট্ৰানজেকচনৰ প্ৰি-ৰাইট লগসমূহ গোট কৰি বেচ কৰা হয়; অবজেক্ট ষ্ট’ৰেজ স্তৰলৈ স্থায়ীভাৱে ৰাইট কৰি কনফাৰ্মেচন পোৱাৰ পিছতহে ক্লায়েণ্টলৈ কমিট সফলতা ঘূৰাই দিয়া হয়।

  বহু-ন’ড ক্লাষ্টাৰত লগসমূহ অধঃস্তৰৰ বহু-মেচিন ৰেডাণ্ডেণ্ট ডিস্ক-ৰাইটৰে পাৰ হয়; ক্লায়েণ্টে `COMMIT` সফলতা পোৱাৰ পিছত, পৰৱৰ্তী মিলিছেকেণ্ডতেই গণনা ন’ডৰ বিদ্যুৎ বিচ্ছেদ হ’লেও কমিট কৰা তথ্য কেতিয়াও নহেৰুৱায় (শূন্য তথ্য-ক্ষতি), আৰু কমিট নকৰ

  নিম্নস্তৰৰ key-value ইঞ্জিনে সমান্তৰালভাৱে ঐচ্ছিক asynchronous batch flush মোড সংৰক্ষিত কৰি আছে, যি অতি চমু সময়ৰ data loss সহন কৰিব পৰা আৰু চৰম throughput ৰ দাবি থকা cache-প্ৰকাৰৰ দৃশ্যত প্ৰয়োজন অনুসৰি ব্যৱহাৰ কৰিব পাৰি; আনহাতে standard SQL transaction-সমূহে প্ৰাতিশক্তিতে synchronous flush নিশ্চিত কৰে।

## বিতৰণ transaction-ৰ implementation

- কেন্দ্ৰীয় সময়-নিৰ্দেশক নথাকৰণ আৰু multi-version snapshot:

  AnyDB-এ স্বতন্ত্ৰ কেন্দ্ৰীয় সময়-নিৰ্দেশক সার্ভৰৰ ওপৰত নিৰ্ভৰশীল নহয়, যাৰ ফলত কেন্দ্ৰীয় single-point bottleneck আৰু node-বিচাৰিত timestamp প্ৰাপ্ত কৰাৰ addition-আলিক round-trip এৰাই ৰখা হয়।

  প্ৰতিটো node-য়ে hybrid logical clock (HLC) ব্যৱহাৰ কৰি global monotonically increasing version timestamp সৃষ্টি কৰে, সকলো data-ক key আৰু timestamp-ৰ multi-version format-ত সংৰক্ষণ কৰা হয়, read request-সমূহে প্ৰত্যক্ষভাৱে উপযুক্ত snapshot version পঢ়ে, read আৰু write-ত পৰস্পৰ বাধা নহয়।

- local write buffer আৰু lightweight savepoint:

  transaction চলাকালীনত সমূহ modification প্ৰথমে local overlay-ত cache কৰা হয়, commit-ৰ আগত নিম্নস্তৰৰ storage-ত কোনো দূষিত নহয়।

  nested `SAVEPOINT` আৰু local rollback-এ শুধু সেই sub-transaction-ৰ নিজৰ modification কৰা key-সমূহ undo কৰে, overhead sub-transaction-ৰ modification quantity-ৰ সমানুপাতিক, জটিল business logic আৰু exception handling-ৰ বাবে উপযুক্ত।

- এক shard-ত সমন্বয়হীন দ্ৰুত পথ:

  অধিকাংশ single-database বা single-shard transaction-ৰ বাবে জটিল two-phase commit আৰম্ভ কৰাৰ প্ৰয়োজন নাই।

  commit-ৰ সময়ত যদি সকলো modification একেই shard-ত পৰে, ইঞ্জিনে প্ৰত্যক্ষভাৱে shard-ৰ ভিতৰত sequentialভাৱে write conflict আৰু precondition ৰ পৰীক্ষা কৰে, এটা synchronous group commit-ৰ মাধ্যমেত log-ত লিখি atomic effect-ত উন্নীত কৰে, addition transaction status record নাই, আৰু cross-node coordination overhead-ো নাই।

- shard-বিন্ধুত প্ৰয়োজন অনুসৰি দু-ধাপ commit:

  এটা transaction-এ একেলগে বহু shard-ত modification কৰিলে, primary key-ক single atomic commit point হিচাপে গ্ৰহণ কৰি two-phase commit লৈ auto-আপগ্ৰেড কৰা হয়:

  প্ৰথম phase (prepare): সকলো participating shard-ত concurrentভাৱে persistent intent lock (primary key position আৰু expiry time সংজ্ঞায়িত) আৰু pending record লিখি synchronous flush কৰা হয়; যিকোনো shard-ত conflict পোৱা হ'লে তৎক্ষণাৎ abort আৰু intent lock cleanup কৰা হয়।

  দ্বিতীয় phase (primary key atomic commit): primary key-সংলগ্ন shard-ত committed status আৰু commit timestamp লিখি synchronous flush কৰা হয়। এই step-এ এয়াই সফল হ'লে, গোটেই distributed transaction-টো atomic effect-ত উন্নীত হোৱা বুলি ঘোষণা কৰা হয়; coordinator node-এ সেই মুহূৰ্তত crash হ'লেও, পিছত residual intent lock পঢ়া request-সমূহে autoভাৱে primary key status ৰ query কৰি commit progression বা expired lock cleanup কৰে।

  তৃতীয় phase (secondary shard effect): বাকী participating shard-সমূহৰ intent lock-ক formal data version-লৈ convert কৰি lock record cleanup কৰা হয়, concurrentভাৱে।

- সম্পূৰ্ণ isolation level আৰু pessimistic row lock:

  PostgreSQL standard-ৰ `READ COMMITTED` (default, প্ৰতিটো statement-ত latest committed snapshot পঢ়া), `REPEATABLE READ` (transaction-level snapshot isolation) আৰু distributed `SERIALIZABLE` (commit-ৰ সময়ত read set আৰু predicate epoch ৰ verify কৰি write skew ৰ পৰা ৰক্ষা) প্ৰত্যক্ষভাৱে support কৰা হয়।

  সমন্বয়ভাৱে `SELECT ... FOR UPDATE` আৰু `FOR SHARE` pessimistic row lock support কৰা হয়, high-contention hotspot row update-ত প্ৰত্যক্ষভাৱে queue-ত লগ পাই lock কৰা হয়, optimistic retry-ৰ idle spin এৰাই ৰখা হয়।

## অনন্ত database আৰু অনন্ত table

native PostgreSQL-ত প্ৰতিটো DB বা table সৃষ্টি কৰিলে, file system-ত নতুন directory, বহু physical file আৰু system catalog replication কৰা লাগে, যিয়ে কেই MB-মান disk আৰু significant resident memory আৰু file handle ব্যৱহাৰ কৰে, দশ হাজাৰৰ ওচৰাওচৰি গ'লে node-টো collapse কৰি পেলায়।

AnyDB-ত, প্ৰতিটো organization, database আৰু table unified ordered key space-ত lightweight numbered prefix তুলে, সকলো row data, index আৰু system catalog unified key-value encoding-ত সংৰক্ষিত হয়।

DB আৰু table সৃষ্টিত physical file সৃষ্টি নহয়, individual process বা fixed memory pool assign নহয়: নতুন empty organization বা empty database খনিত, disk-ত প্ৰায় 1 KB metadata বৃদ্ধি; নতুন empty table খনিত, কেই শ-মান byte table structure metadata বৃদ্ধি।

runtime metadata আৰু data block-সমূহ demand-মতে load হয়, idle হ'লে auto-evict হয়। cluster-ত মিলিয়ন-গণত agent-সৃষ্টি কৰি দীৰ্ঘকালিন dormant DB আৰু table থাকিলেও, request নথাকালৈত memory overhead প্ৰায় শূন্য, request আহিলে তৎক্ষণাৎ response, business volume explosion-ত একেই নিম্নস্তৰৰ shard mechanism-এ auto horizontal scale-up কৰে।

## দূৰবাটি plan

পিছত একেই foundation-ত Valkey, MariaDB আৰু Oracle protocol support expand কৰা হ'ব।

ই কেৱল বহু database-ক একেই process-ত দিছা নহয়, বৰং নিম্নস্তৰৰ decoupled design-ৰ পৰা উদ্ভৱিত:

- protocol আৰু storage execution decoupled:

  object storage, distributed transaction key-value, index, full-text search আৰু generic SQL query plan আৰু executor, সকলো specific database wire protocol-ৰ পৰা decoupled।

  নতুন database protocol connect কৰিবলৈ, শুধু corresponding network protocol আৰু syntax dialect adapter implement কৰিলেই পৰিচালনা হয়, verified storage আৰু execution kernel-ক প্ৰত্যক্ষভাৱে reuse কৰিব পাৰি।

- unified multi-tenant আৰু key space isolation:

  network listen, organization isolation, permission verification আৰু real-time usage metering design-ৰ পৰাই engine type-ৰ মতে abstract, বিভিন্ন protocol-সমূহ independent key space prefix-ত data ৰাখে, একটোৱে আনটোত বাধা নহয়।

  ভৱিষ্যতত বহু database protocol enable কৰিলেও, একেই storage cluster আৰু ops system maintain কৰিলেই হ'ব, প্ৰতিটো database-ৰ বাবে individual deploy আৰু backup-ৰ প্ৰয়োজন নহয়।

## next step

- [function runtime আৰু extension service](./runtime.md): একেই process-ত serverless function, scheduled task আৰু website backend infrastructure বুজা।
- [PostgreSQL provision আৰু permission](../pg/provision.md): organization, database, role সৃষ্টি আৰু built-in extension enable।
- [connection আৰু daily use](../pg/usage.md): `psql`, language driver, vector search, scheduled task আৰু billing query ব্যৱহাৰ।
- [online cluster](../deploy/cluster.md): three-node high-availability বা storage-compute separated cluster deploy।
