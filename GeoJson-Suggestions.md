== Existing tools ==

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
                [
                  -106.8456,
                  41.1083
                ],
                [
                  -106.82,
                  40.8744
                ],
                [
                  -106.1453,
                  40.9864
                ],
                [
                  -106.3642,
                  41.2489
                ]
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