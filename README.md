# Alennusperusteiden ekosysteemi

Täältä löytyvät Findynetin tukeman erityisryhmien alennusperusteiden luottamusekosysteemin todisteiden määrittelyt.

## Todisteiden rakenne

Eläkeläistodisteen `vct`-määritys löytyy tiedostosta [credentials/v3/PensionCredentialVCT.json](credentials/v3/PensionCredentialVCT.json).

## Sääntökirja

Luonnos eläkeläistodisteen [Attestation Rulebookista](rulebooks/pension/0.1/rulebook-pension.md) (englanniksi) määrittelee todisteen EUDI-lompakoille [EU:n sääntökirjapohjan](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/tree/main/template) mukaisesti. Se asettaa säännöt, joita `vct`-määritys ei pysty ilmaisemaan: pakolliset ja valikoivasti näytettävät tiedot, voimassaolon, haltijaan sitomisen, luottamuksen OpenID Federationin kautta ja todisteen mitätöinnin. [`schema-meta.json`](rulebooks/pension/0.1/schema-meta.json) on sitä vastaava koneluettava tietue todisteluetteloa varten ([EC TS11](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md), luku 4.3).

## Ulkoasumääritykset

Eläkeläistodisteen SVG-malline löytyy tiedostosta [templates/svg/PensionCredential_v3_fi.svg](templates/svg/PensionCredential_v3_fi.svg). (Kieliversiot [PensionCredential_v3_en.svg](templates/svg/PensionCredential_v3_en.svg) ja [PensionCredential_v3_sv.svg](templates/svg/PensionCredential_v3_sv.svg).)

## Esimerkit

Esimerkki eläkeläistodisteesta JWT-muodossa löytyy tiedostosta [examples/sd-jwt-vc/pensioncredential-v3.jwt](examples/sd-jwt-vc/pensioncredential-v3.jwt). Sen sisältöä voi tarkastella esimerkiksi palvelussa [jwt.io](https://jwt.io).

Esimerkki todisteen myöntäjän `issuer metadata` -asetuksista löytyy tiedostosta [examples/openid-credential-issuer-v3.json](examples/openid-credential-issuer-v3.json).
