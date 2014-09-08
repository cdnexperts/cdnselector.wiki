We use mocha for unit tests, which can be installed using:

`npm install -g  mocha`

The unit tests are divided into 2 folders:

* test - 'real' unit tests that have no external dependencies
* integration_tests - these tests depend on having a local CouchDB instance and connectivity to a stubbed Velocix Server-side routing interface hosted on our webserver.

To run the tests, make sure you are in the uppermost directory of the repo:

`mocha --recursive --reporter list tests`

or

`mocha --recursive --reporter list integration-tests`

You should see output similar to this:

```
doofus-2:cdnselector tony$ mocha --recursive --reporter list integration-tests/

  ․ cdns-frontend [A: IP Whitelist] A1: Untokenized request from on-net client should be sent to velocix via SSCS: 7190ms
  ․ cdns-frontend [A: IP Whitelist] A2: Untokenized request from off-net client should be sent to Amazon: 1061ms
    cdns-frontend [B: Inbound Velocix Tokens] B1: should allow an inbound Velocix token in the querystring to pass-thru unchanged to the Velocix C  ․ cdns-frontend [B: Inbound Velocix Tokens] B1: should allow an inbound Velocix token in the querystring to pass-thru unchanged to the Velocix CDN: 2120ms
    cdns-frontend [B: Inbound Velocix Tokens] B2: should transfer an inbound Velocix token in a Cookie to the querystring (otherwise unchanged) to  ․ cdns-frontend [B: Inbound Velocix Tokens] B2: should transfer an inbound Velocix token in a Cookie to the querystring (otherwise unchanged) to the Velocix CDN: 2101ms
  ․ cdns-frontend [B: Inbound Velocix Tokens] B3: should reject an invalid Velocix token: 2102ms
  ․ cdns-frontend [B: Inbound Velocix Tokens] B4: should convert a Velocix token into an Akamai token (original token removed): 1062ms
  ․ cdns-frontend [B: Inbound Velocix Tokens] B5: should convert a Velocix token into an Amazon signed URL (original token removed): 1083ms
  ․ cdns-frontend [B: Inbound Velocix Tokens] B6: should remove the Velocix token if routing to the Generic CDN: 1093ms
  ․ cdns-frontend [C: Inbound Akamai Tokens] C1: should allow an inbound Akamai token to pass-thru unchanged to the Akamai CDN: 1053ms
  ․ cdns-frontend [C: Inbound Akamai Tokens] C2: should reject an invalid Akamai token: 2101ms
  ․ cdns-frontend [C: Inbound Akamai Tokens] C3: should convert an Akamai token into a Amazon signed URL (original token removed): 1056ms
  ․ cdns-frontend [C: Inbound Akamai Tokens] C4: should convert an Akamai token into an Velocix token (original token removed): 2104ms
  ․ cdns-frontend [C: Inbound Akamai Tokens] C5: should remove the Akamai token if routing to the Generic CDN: 1064ms
  ․ cdns-frontend [D: Inbound Amazon Signed URL] D1: should allow an inbound Amazon SignedURL to pass-thru unchanged to the Amazon CDN: 1053ms
  ․ cdns-frontend [D: Inbound Amazon Signed URL] D2: should reject an invalid Signed URL: 1075ms
  ․ cdns-frontend [D: Inbound Amazon Signed URL] D3: should convert an Amazon Signed URL into a Velocix token (original signature removed): 2106ms
  ․ cdns-frontend [D: Inbound Amazon Signed URL] D4: should convert an Amazon Signed URL into an Akamai token (original token removed): 1054ms
  ․ cdns-frontend [D: Inbound Amazon Signed URL] D5: should remove the Amazon signature if routing to the Generic CDN: 1056ms
  ․ cdns-frontend [E: General Behaviour/Bug validation] E1: Providers without hostnames should be skipped over: 1051ms
    console #startup should startup ok: Console server listening on port 4000
  ․ console #startup should startup ok: 42ms

  20 passing (33 seconds)
```