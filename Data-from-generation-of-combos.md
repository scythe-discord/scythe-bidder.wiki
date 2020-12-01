# Data generated on 01st December, 2020 <br>
The algorithm has been modified to reject a set of valid combos with a probability of **0.1425*n** where 
* n = 2 if both Industrial and Patriotic are present in the set
* n = 1 if only one of Industrial and Patriotic is present in the set
* n = 0 if neither Industrial or Patriotic is present in the set
The following dataset has been obtained with this algorithm and the probability of each valid faction-player mat combination being generated is essentially equal.

## Dataset
4 Players with IFA<br>
Number of sets of valid game combos that were generated: 1,000,000<br>
Sets rejected (sets with banned combos + sets rejected due to above modification): 406,868<br>
```
"Togawa",  582670
"Crimea",  543062
"Saxony",  582068
"Polania",  582780
"Albion",  583111
"Nordic",  583698
"Rusviet",  542611

"Industrial",  506551
"Engineering",  596942
"Militant",  596893
"Patriotic",  507020
"Innovative",  597103
"Mechanical",  597727
"Agricultural",  597764

"TogawaIndustrial",  83265
"TogawaEngineering",  83506
"TogawaMilitant",  83503
"TogawaPatriotic",  83073
"TogawaInnovative",  82982
"TogawaMechanical",  83267
"TogawaAgricultural",  83074

"CrimeaIndustrial",  90516
"CrimeaEngineering",  90513
"CrimeaMilitant",  90203
"CrimeaPatriotic",  0
"CrimeaInnovative",  90366
"CrimeaMechanical",  90483
"CrimeaAgricultural",  90981

"SaxonyIndustrial",  82926
"SaxonyEngineering",  82940
"SaxonyMilitant",  83282
"SaxonyPatriotic",  83312
"SaxonyInnovative",  82995
"SaxonyMechanical",  83116
"SaxonyAgricultural",  83497

"PolaniaIndustrial",  83185
"PolaniaEngineering",  82753
"PolaniaMilitant",  82936
"PolaniaPatriotic",  83451
"PolaniaInnovative",  83157
"PolaniaMechanical",  83924
"PolaniaAgricultural",  83374

"AlbionIndustrial",  83102
"AlbionEngineering",  83658
"AlbionMilitant",  82591
"AlbionPatriotic",  83489
"AlbionInnovative",  83440
"AlbionMechanical",  83194
"AlbionAgricultural",  83637

"NordicIndustrial",  83557
"NordicEngineering",  83468
"NordicMilitant",  83581
"NordicPatriotic",  83261
"NordicInnovative",  83264
"NordicMechanical",  83105
"NordicAgricultural",  83462

"RusvietIndustrial",  0
"RusvietEngineering",  90104
"RusvietMilitant",  90797
"RusvietPatriotic",  90434
"RusvietInnovative",  90899
"RusvietMechanical",  90638
"RusvietAgricultural",  89739
```


# Data generated on 23rd November, 2020 <br>
We have two datasets for this algorithm (generate faction-mat combos for the required number of players, and re-generate if banned combos are present). The probability of regeneration seems to be a little less than 1/6. [Dataset 1](https://github.com/scythe-discord/scythe-bidder/wiki/Data-from-generation-of-combos#dataset-1) includes the numbers for banned combos to prove that the simple algorithm does generate all combos with equal probability. [Dataset 2](https://github.com/scythe-discord/scythe-bidder/wiki/Data-from-generation-of-combos#dataset-2) excludes the numbers for banned combos to show that the chance of getting "Industrial" or "Patriotic" is ~8-9% higher than for the other mats for any faction. This is because the existence of these combos reduces the probability of a banned combo being generated (or vice versa).

## Dataset 1
4 Players with IFA<br>
Number of sets of valid game combos that were generated: 1,000,000<br>
Number of sets that including banned combos: 192921<br>
Data including banned combos

```
"Togawa",  677594
"Crimea",  676523
"Saxony",  676840
"Polania",  677240
"Albion",  677365
"Nordic",  678040
"Rusviet",  675726

"Industrial",  677441
"Engineering",  677246
"Militant",  677900
"Patriotic",  676000
"Innovative",  676896
"Mechanical",  676423
"Agricultural",  677422

"TogawaIndustrial",  96373
"TogawaEngineering",  97114
"TogawaMilitant",  97349
"TogawaPatriotic",  96504
"TogawaInnovative",  96924
"TogawaMechanical",  96476
"TogawaAgricultural",  96854

"CrimeaIndustrial",  97175
"CrimeaEngineering",  96422
"CrimeaMilitant",  96269
"CrimeaPatriotic",  96058
"CrimeaInnovative",  96839
"CrimeaMechanical",  96526
"CrimeaAgricultural",  97234

"SaxonyIndustrial",  97079
"SaxonyEngineering",  97021
"SaxonyMilitant",  96782
"SaxonyPatriotic",  96453
"SaxonyInnovative",  96253
"SaxonyMechanical",  96492
"SaxonyAgricultural",  96760

"PolaniaIndustrial",  96522
"PolaniaEngineering",  96840
"PolaniaMilitant",  97287
"PolaniaPatriotic",  96798
"PolaniaInnovative",  96397
"PolaniaMechanical",  96801
"PolaniaAgricultural",  96595

"AlbionIndustrial",  96432
"AlbionEngineering",  96730
"AlbionMilitant",  97163
"AlbionPatriotic",  96424
"AlbionInnovative",  97155
"AlbionMechanical",  96320
"AlbionAgricultural",  97141

"NordicIndustrial",  96997
"NordicEngineering",  96831
"NordicMilitant",  96391
"NordicPatriotic",  97053
"NordicInnovative",  97181
"NordicMechanical",  97024
"NordicAgricultural",  96563

"RusvietIndustrial",  96863
"RusvietEngineering",  96288
"RusvietMilitant",  96659
"RusvietPatriotic",  96710
"RusvietInnovative",  96147
"RusvietMechanical",  96784
"RusvietAgricultural",  96275
```

## Dataset 2
4 Players with IFA<br>
Number of sets of valid game combos that were generated: 1,000,000<br>
Number of sets that including banned combos: 185072<br>
Data excluding banned combos

```
"Togawa",  584056
"Crimea",  540198
"Saxony",  583223
"Polania",  583445
"Albion",  584181
"Nordic",  585424
"Rusviet",  539473

"Industrial",  540474
"Engineering",  584155
"Militant",  583636
"Patriotic",  540219
"Innovative",  583663
"Mechanical",  584296
"Agricultural",  583557

"TogawaIndustrial",  89105
"TogawaEngineering",  80801
"TogawaMilitant",  81857
"TogawaPatriotic",  88342
"TogawaInnovative",  81236
"TogawaMechanical",  81359
"TogawaAgricultural",  81356

"CrimeaIndustrial",  96670
"CrimeaEngineering",  88951
"CrimeaMilitant",  88480
"CrimeaPatriotic",  0
"CrimeaInnovative",  88880
"CrimeaMechanical",  88967
"CrimeaAgricultural",  88250

"SaxonyIndustrial",  88871
"SaxonyEngineering",  81506
"SaxonyMilitant",  80948
"SaxonyPatriotic",  88705
"SaxonyInnovative",  80808
"SaxonyMechanical",  81028
"SaxonyAgricultural",  81357

"PolaniaIndustrial",  88285
"PolaniaEngineering",  81688
"PolaniaMilitant",  80864
"PolaniaPatriotic",  88931
"PolaniaInnovative",  81015
"PolaniaMechanical",  81368
"PolaniaAgricultural",  81294

"AlbionIndustrial",  88459
"AlbionEngineering",  81188
"AlbionMilitant",  81424
"AlbionPatriotic",  88619
"AlbionInnovative",  81514
"AlbionMechanical",  81805
"AlbionAgricultural",  81172

"NordicIndustrial",  89084
"NordicEngineering",  81576
"NordicMilitant",  81573
"NordicPatriotic",  88955
"NordicInnovative",  81804
"NordicMechanical",  81273
"NordicAgricultural",  81159

"RusvietIndustrial",  0
"RusvietEngineering",  88445
"RusvietMilitant",  88490
"RusvietPatriotic",  96667
"RusvietInnovative",  88406
"RusvietMechanical",  88496
"RusvietAgricultural",  88969
```

# Data generated on 21st November, 2020 <br>
4 Players with IFA, and with Rusviet Industrial and Crimea Patriotic disallowed <br>
Number of times the game combos were generated: 1,000,000
This algorithm generated legal combos by iteratively updating the matrix of allowed legal combos.

```
"Togawa",  571380
"Crimea",  572517
"Saxony",  571370
"Polania",  571470
"Albion",  570726
"Nordic",  571114
"Rusviet",  571423

"Industrial",  523904
"Engineering",  590554
"Militant",  590412
"Patriotic",  524429
"Innovative",  590156
"Mechanical",  590137
"Agricultural",  590408

"TogawaIndustrial",  84905
"TogawaEngineering",  80331
"TogawaMilitant",  80422
"TogawaPatriotic",  84526
"TogawaInnovative",  80690
"TogawaMechanical",  80466
"TogawaAgricultural",  80040

"CrimeaIndustrial",  99740
"CrimeaEngineering",  94441
"CrimeaMilitant",  95281
"CrimeaPatriotic",  0
"CrimeaInnovative",  93978
"CrimeaMechanical",  94484
"CrimeaAgricultural",  94593

"SaxonyIndustrial",  85150
"SaxonyEngineering",  80341
"SaxonyMilitant",  80016
"SaxonyPatriotic",  85227
"SaxonyInnovative",  80237
"SaxonyMechanical",  80397
"SaxonyAgricultural",  80002

"PolaniaIndustrial",  84738
"PolaniaEngineering",  80797
"PolaniaMilitant",  80125
"PolaniaPatriotic",  84552
"PolaniaInnovative",  80295
"PolaniaMechanical",  80393
"PolaniaAgricultural",  80570

"AlbionIndustrial",  84901
"AlbionEngineering",  80068
"AlbionMilitant",  80143
"AlbionPatriotic",  85133
"AlbionInnovative",  79996
"AlbionMechanical",  80017
"AlbionAgricultural",  80468

"NordicIndustrial",  84470
"NordicEngineering",  80141
"NordicMilitant",  80133
"NordicPatriotic",  84975
"NordicInnovative",  80483
"NordicMechanical",  80306
"NordicAgricultural",  80606

"RusvietIndustrial",  0
"RusvietEngineering",  94435
"RusvietMilitant",  94292
"RusvietPatriotic",  100016
"RusvietInnovative",  94477
"RusvietMechanical",  94074
"RusvietAgricultural",  94129
```