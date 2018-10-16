# Suggestion

En se basant sur le format de [Laminar](#Laminar), on peut en plus ajouter

## définition d'horaires d'activation:
* activationTimes: [ "1000-1200", "1-6:0800-1200", "1:0600-0800" ]
* Where 1000-1200 : Activation times in UTC 10:00 to 12:00
* and 1: prefix can be used to specify day of the week (1 is Monday, 7 Sunday) or a day range: (1,6 is Monday to Saturday)

# Existing formats

## FME
[FME](https://www.safe.com/fme/fme-desktop/trial-download/download.php)
```			
{
	"type" : "Feature",
	"geometry" : null,
	"properties" : {
		"PRIMARY_ID" : "<AseUid><codeType>PART</codeType><codeId>ECAC1</codeId></AseUid>",
		"codeType" : "PART",
		"codeId" : "ECAC1",
		"mid" : "436494525",
		"txtLocalType" : "ECAC1",
		"txtName" : "ECAC1",
		"codeDistVerUpper" : "STD",
		"valDistVerUpper" : 999,
		"uomDistVerUpper" : "FL",
		"codeDistVerLower" : "HEI",
		"valDistVerLower" : 0,
		"uomDistVerLower" : "FT"
	}
},
```

## Laminar
[Laminar Data](https://developer.laminardata.aero/documentation/notamdata/v2)
```
    {
      "id": "cddf33b3-2e86-484d-8b1b-84b6a1448cfd",
      "type": "Feature",
      "geometry": {
        "type": "GeometryCollection",
        "geometries": [
          {
            "type": "Polygon",
            "lowerLimit": {
              "uom": "FT",
              "value": 0,
              "reference": "ALT"
            },
            "upperLimit": {
              "uom": "FT",
              "value": 14000,
              "reference": "ALT"
            },
            "coordinates": [
              [
                [
                  -106.3642,
                  41.2489
                ],
                ...
              ]
            ]
          }
        ]
      },
      "properties": {
        "text": "CO..AIRSPACE 25NM NW OF WALDEN, CO..TEMPORARY FLIGHT\nRESTRICTIONS WI AN AREA BOUNDED BY\n411456N/1062151W (LARAMIE VOR/DME LAR246029.6) TO\n405911N/1060843W (LARAMIE VOR/DME LAR208028.5) TO\n405228N/1064912W (ROBERT VOR/DME BQZ353024.7) TO\n410630N/1065044W (ROBERT VOR/DME BQZ349038.7)  TO POINT OF ORIGIN.\nSFC-14000FT. TO PROVIDE A SAFE ENVIRONMENT FOR FIRE FIGHTING\nACFT OPS. PURSUANT TO 14 CFR SECTION 91.137(A)(2) TEMPORARY FLIGHT\nRESTRICTIONS ARE IN EFFECT. CASPER INTERAGENCY DISPATCH CENTER\nTELEPHONE 307-233-1141 OR FREQ 128.800/THE RYAN FIRE IS IN CHARGE OF\nTHE OPERATION. ZDV ARTCC OMIC 303-651-4248 IS THE FAA CDN FACILITY.",
        "type": "N",
        "year": 2018,
        "qcode": "QXXXX",
        "issued": "2018-09-23T17:56:00Z",
        "number": 7064,
        "location": "KZDV",
        "effectiveEnd": "2018-10-23T02:00:00Z",
        "publisherNOF": "FDC",
        "translations": [
          {
            "type": "LOCAL_FORMAT",
            "simpleText": "!FDC 8/7064 ZDV CO..AIRSPACE 25NM NW OF WALDEN, CO..TEMPORARY FLIGHT\nRESTRICTIONS WI AN AREA BOUNDED BY\n411456N/1062151W (LARAMIE VOR/DME LAR246029.6) TO\n405911N/1060843W (LARAMIE VOR/DME LAR208028.5) TO\n405228N/1064912W (ROBERT VOR/DME BQZ353024.7) TO\n410630N/1065044W (ROBERT VOR/DME BQZ349038.7)  TO POINT OF ORIGIN.\nSFC-14000FT. TO PROVIDE A SAFE ENVIRONMENT FOR FIRE FIGHTING\nACFT OPS. PURSUANT TO 14 CFR SECTION 91.137(A)(2) TEMPORARY FLIGHT\nRESTRICTIONS ARE IN EFFECT. CASPER INTERAGENCY DISPATCH CENTER\nTELEPHONE 307-233-1141 OR FREQ 128.800/THE RYAN FIRE IS IN CHARGE OF\nTHE OPERATION. ZDV ARTCC OMIC 303-651-4248 IS THE FAA CDN FACILITY.\n1809231900-1810230200"
          }
        ],
        "effectiveStart": "2018-09-23T19:00:00Z"
      }
    },
```