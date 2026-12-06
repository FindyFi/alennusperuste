# Attestation Rulebook for attestations of type Pensioner's credential

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.1 | 2026-12-06 | Draft, not accepted | First draft. |

**Schema Provider:** Findynet Cooperative

**Contact and feedback:** [github.com/FindyFi/alennusperuste/issues](https://github.com/FindyFi/alennusperuste/issues)

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of [EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Pensioner's credential* (in Finnish *Todistus Kelan eläkkeestä*, in Swedish *Intyg om pension från Kela*, in English *Kela Pension Credential*), issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It shows that the holder receives a pension paid by the Social Insurance Institution of Finland (Kela), according to Kela's pension decision. Its main use is as grounds for a discount for pensioners, for example in public transport or at a museum.

The attestation says only that a pension paid by Kela is in force. It doesn't say which pension it is or how much it is.

A Pensioner's credential is a non-qualified electronic attestation of attributes (EAA). Only Kela issues it ([chapter 5](#5-trust-anchors)). Kela is a public sector body responsible for an authentic source, but it doesn't issue this type as an electronic attestation of attributes issued by or on behalf of a public sector body (Pub-EAA) under Article 45f and Annex VII of the [European Digital Identity Regulation].

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in [section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours, claim labels in Finnish, Swedish and English, and card templates). This Rulebook adds the rules the type metadata can't express: which claims are mandatory, which may or must be selectively disclosable, validity, holder binding, trust and revocation.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of an encoding. Chapter 3 specifies the SD-JWT VC encoding, the only one this version defines. Chapters 4 to 6 cover usage, trust anchors and revocation, and chapter 7 compliance. Annex A lists the open issues of this draft.

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC 2119, i.e., to indicate requirements, recommendations and options specified in this document. In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF]. In addition:

- **Kela:** the Social Insurance Institution of Finland (Kansaneläkelaitos, Folkpensionsanstalten).
- **Pension decision:** Kela's decision to pay the subject a pension. A decision can be open-ended, as for an old-age pension, or end on a date, as for a disability pension granted as a fixed-term rehabilitation benefit.
- **Personal identity code:** the Finnish personal identity code (henkilötunnus, personbeteckning) assigned in the Population Information System.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are flat and few, so that a Relying Party can ask for exactly what it needs. The attributes about the pension have Finnish names. The optional attributes about the subject's name and date of birth are those of the [PID Rulebook], under the same names, so that a Relying Party can compare them with a PID.

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA (requirement EAA-5.2.2.1-01).

*Date* is an ISO 8601 full date (`YYYY-MM-DD`). Dates are in Finnish time.

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `Hetu` | The subject's personal identity code. | string | `131052-308T` |
| `Voimassa` | Whether the subject's pension decision is in force. It SHALL be `true`: an issuer SHALL NOT issue an attestation of this type to a person who has no pension decision in force. | boolean | `true` |
| `Muodostettu` | The date on which the attestation was issued. It SHALL be the date of `iat` ([section 2.5](#25-mandatory-metadata)). Wallets show it on the card, so that the holder and a Relying Party can see how recent the attestation is. | Date | `2026-12-06` |

### 2.3 Optional attributes

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `name` | The subject's full name. | string | `Maija Liisa Meikäläinen` |
| `given_name` | All of the subject's first names, as in the [PID Rulebook]. | string | `Maija Liisa` |
| `family_name` | The subject's surname(s), as in the [PID Rulebook]. | string | `Meikäläinen` |
| `birth_date` | The subject's date of birth, as in the [PID Rulebook]. | Date | `1952-10-13` |

### 2.4 Conditional attributes

None.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://alennusperuste.todiste.fi/credentials/v3/PensionCredential` |
| `iss` | The issuer: the URI of the technical service that issues the attestation, not a general URI of Kela such as its website. It SHALL be that service's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://credentials.kela.example` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1796544000` |

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=` |
| `cnf` | The public key the attestation is bound to, if the issuer binds it ([chapter 4](#4-attestation-usage)). | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://credentials.kela.example` |
| `nbf` | Start of validity. | number | `1796544000` |
| `jti` | Identifier of the attestation. | string | `urn:uuid:5d2f8a1c-3e7b-4c9d-a6f0-81b4e2c7d935` |
| `status` | Status information for revocation ([chapter 6](#6-revocation)). | object | `{"status_list": {"idx": 4182, "uri": "https://credentials.kela.example/status/1"}}` |

### 2.7 Conditional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `exp` | End of validity. It SHALL be present if the pension decision ends on a date, and SHALL then be no later than the end of that date. It MAY be absent if the decision is open-ended. | number | `1830290399` |

An attestation of an open-ended pension decision is long-lived by default: it has no `exp`, and it stays valid until it is revoked ([chapter 6](#6-revocation)) or replaced. A Relying Party that needs a more recent proof, for example because it grants a benefit for a long period, MAY refuse an attestation whose `iat` is older than a limit it sets. It SHOULD then tell the holder the limit and why it needs a recent proof, for example in the terms of the benefit and in the message it shows when it refuses an attestation. The holder can then obtain a new attestation from the issuer.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT header `typ` `dc+sd-jwt`.

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a profile for high-assurance credentials. An attestation of this type is a non-qualified EAA, issued at the level of security of the catalogue record, and it isn't necessarily device-bound ([chapter 4](#4-attestation-usage)).

The Verifiable Credential Type is:

```text
https://alennusperuste.todiste.fi/credentials/v3/PensionCredential
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't change: changes are published as a new version under a new URL. The type metadata's SHA-256 integrity value is `sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=`. The earlier versions `credentials/v1/PensionCredential` and `credentials/v2/PensionCredential` are superseded and have no Rulebook.

Each attribute of chapter 2 is encoded as a top-level claim of the same name, except `birth_date`, which is encoded as `birthdate`, as in the [PID Rulebook].

#### Selective disclosure

Following ARB_30:

- The claims that identify the subject (`Hetu`, `name`, `given_name`, `family_name` and `birthdate`) SHALL be selectively disclosable. The holder can then prove that they receive a pension without revealing who they are.
- `Voimassa` and `Muodostettu` MAY be selectively disclosable, at the issuer's choice.
- The metadata of sections 2.5 to 2.7 SHALL NOT be selectively disclosable, as [SD-JWT VC] requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable, because an attestation identifier lets Relying Parties link presentations.

#### Claims registered with IANA

| Data Identifier | Attribute identifier | Encoding format | Reference/Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `name` | `name` | string | [OIDC], section 5.1 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `birth_date` | `birthdate` | string, `YYYY-MM-DD` | [OIDC], section 5.1; as in the [PID Rulebook] | MUST |
| `iss` | `iss` | string | [RFC 7519], section 4.1.1 | MUST NOT |
| `iat` | `iat` | number | [RFC 7519], section 4.1.6 | MUST NOT |
| `nbf` | `nbf` | number | [RFC 7519], section 4.1.5 | MUST NOT |
| `exp` | `exp` | number | [RFC 7519], section 4.1.4 | MUST NOT |
| `jti` | `jti` | string | [RFC 7519], section 4.1.7 | MAY |
| `cnf` | `cnf` | object | [RFC 7800] | MUST NOT |
| `vct` | `vct` | string | [SD-JWT VC] | MUST NOT |
| `vct#integrity` | `vct#integrity` | string | [SD-JWT VC] | MUST NOT |
| `status` | `status` | object | [Token Status List] | MUST NOT |

#### Private names specific to this attestation type

Following ARB_06b, the following claim names are Private Names specific to this attestation type.

| Data Identifier | Attribute identifier | Encoding format | Notes | Disclosable |
| --- | --- | --- | --- | --- |
| `Hetu` | `Hetu` | string | The personal identity code, in the form the Population Information System gives it, such as `131052-308T`. The PID's `personal_administrative_number` carries the same value for a Finnish person. | MUST |
| `Voimassa` | `Voimassa` | boolean | Always `true` | MAY |
| `Muodostettu` | `Muodostettu` | string | Full date, `YYYY-MM-DD` | MAY |
| `fed` | `fed` | string | The issuer's OpenID Federation Entity Identifier, as [DIIP] uses it | MUST NOT |

Issuers SHALL NOT add claims about the subject other than those of chapter 2, such as the kind or amount of the pension. Relying Parties SHALL ignore claims they don't understand.

#### Example

The repository's [example payload](../../../examples/sd-jwt-vc/pensioncredential-v3-payload.json) and [SD-JWT VC](../../../examples/sd-jwt-vc/pensioncredential-v3.jwt) show an issued attestation from a demonstration issuer. The claims before signing, for an open-ended pension decision:

```json
{
  "vct": "https://alennusperuste.todiste.fi/credentials/v3/PensionCredential",
  "vct#integrity": "sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=",
  "iss": "https://credentials.kela.example",
  "iat": 1796544000,
  "Hetu": "131052-308T",
  "Voimassa": true,
  "Muodostettu": "2026-12-06"
}
```

`131052-308T` is a test personal identity code published by the Digital and Population Data Services Agency, not that of a real person.

### 3.3 W3C Verifiable Credentials Data Model-based encoding

This version of the Rulebook doesn't define a W3C VCDM encoding.

## 4 Attestation usage

Holder binding is optional, and the catalogue record says `bindingType` `none`.

- An issuer MAY bind the attestation to a key of the Wallet Unit with a `cnf` claim, for example because a wallet refuses unbound credentials. If it does, the key SHALL be one whose possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession).
- A Relying Party SHALL NOT reject an attestation of this type only because it has no `cnf`, or because it is presented without a Key Binding JWT.

The reasons are:

- **Portability.** The holder should be able to move the attestation from one wallet to another. A device-bound attestation can't be moved, only issued again, and a long-lived attestation ([section 2.7](#27-conditional-metadata)) is meant to be kept.
- **Presentation by a third party.** The subject isn't always the one who presents the attestation. For example, a relative or a carer may buy a discounted ticket for a pensioner.

The subject is identified by attributes instead: `Hetu`, and the name and date of birth if the issuer includes them. A Relying Party that needs to know that the attestation belongs to the person in front of it SHALL request such attributes and check them against the person's identity in some other way, for example against a PID presented in the same transaction (its `personal_administrative_number`, or its `family_name`, `given_name` and `birth_date`), or against an identity document. A holder who withholds them presents a bearer credential, which proves only that some person receives a pension from Kela.

The personal identity code is personal data whose processing national law restricts (in Finland, section 29 of the Data Protection Act 1050/2018). A Relying Party SHALL request `Hetu` only when it needs to identify the subject and is entitled to process the personal identity code.

This attribute-based binding can't be expressed in the catalogue record: TS11's `bindingType` values `claim`, `key` and `biometric` are forms of cryptographic or biometric binding.

An attestation of this type is not cryptographically bound to another attestation, such as a PID: there is no approved method for that yet.

The issuer SHALL establish that the person it issues the attestation to is the subject, with electronic identification at level of assurance substantial or high. This Rulebook places no restriction on which Relying Parties may request the attestation. The catalogue record gives the level of security `iso_18045_basic`, because the attestation isn't necessarily bound to a secure device.

## 5 Trust anchors

Trust in issuers of this attestation type is established with [OpenID Federation].

- The trust anchor's Entity Identifier is `https://findy.trustregistry.eu`. **This is a placeholder for version 0.1 and will change in version 1.0.**
- Only Kela SHALL issue attestations of this type. The trust anchor, or an intermediate authority under it, SHALL admit an issuer of this type only if it is Kela's issuing service.
- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata` SHALL include `openid_credential_issuer`, whose `jwks` contains the key that signs the attestation, identified by the `kid` of the attestation's JWT header. It SHOULD also include the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for wallets that don't support OpenID Federation. That metadata doesn't establish trust in the issuer.
- A Relying Party SHALL verify the attestation's signature with a key it has obtained through a valid trust chain to the trust anchor, and SHALL reject an attestation whose issuer has no valid trust chain.

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with `frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

## 6 Revocation

An issuer MAY make its attestations revocable with a `status` claim referring to an [IETF Token Status List][Token Status List]. If it does, it SHALL revoke the attestation when the pension decision ends earlier than the attestation's `exp`, or when it ends at all if the attestation has no `exp`, and a Relying Party SHOULD check the status before accepting the attestation.

An attestation without `status` can't be revoked. A Relying Party that has to be sure that the pension is still in force can limit how old an attestation it accepts ([section 2.7](#27-conditional-metadata)).

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose between short-lived and revocable attestations doesn't apply.

## 7 Compliance

- **Legal category:** non-qualified electronic attestation of attributes under the [European Digital Identity Regulation]. Registration in the catalogue of attestations is optional for this category ([EC TS11], section 4.1).
- **Format:** SD-JWT VC ([SD-JWT VC]), issued over [OpenID4VCI] and presented over [OpenID4VP].
- **Trust model:** [OpenID Federation].
- **Personal data:** the personal identity code is processed under section 29 of the Finnish Data Protection Act (1050/2018) ([chapter 4](#4-attestation-usage)).
- **Catalogue record:** the `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of [EC TS11], Annex A.2.

## 8 References

| Reference | Description |
| --- | --- |
| [ARF] | [EUDI Wallet Architecture and Reference Framework](https://eudi.dev/latest/) |
| [Topic 12] | [ARF Annex 2, Topic 12: Attestation Rulebooks](https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/) |
| [European Digital Identity Regulation] | [Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183](https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng) |
| [EC TS11] | [EC TS11, Specification of interfaces and formats for the catalogue of attributes and the catalogue of attestations](https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md) |
| [ETSI TS 119 472-1] | [ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements](https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf) |
| [PID Rulebook] | [EUDI Wallet, PID Rulebook](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md) |
| [VCT] | [Pensioner's credential SD-JWT VC Type Metadata, v3](https://alennusperuste.todiste.fi/credentials/v3/PensionCredential) |
| [SD-JWT VC] | [IETF, SD-JWT-based Verifiable Credentials](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) |
| [HAIP] | [OpenID4VC High Assurance Interoperability Profile 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html) |
| [OpenID4VCI] | [OpenID for Verifiable Credential Issuance 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) |
| [OpenID4VP] | [OpenID for Verifiable Presentations 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) |
| [OpenID Federation] | [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) |
| [DIIP] | [Decentralized Identity Interop Profile (DIIP)](https://fidescommunity.github.io/DIIP/) |
| [Token Status List] | [IETF, Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) |
| [OIDC] | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) |
| [RFC 7519] | [JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) |
| [RFC 7800] | [Proof-of-Possession Key Semantics for JWTs](https://www.rfc-editor.org/rfc/rfc7800) |
| [W3C SRI] | [Subresource Integrity](https://www.w3.org/TR/sri/) |

## Annex A: Open issues

Questions to resolve before version 1.0:

1. **Trust anchor.** `https://findy.trustregistry.eu` is a placeholder. Version 1.0 names the federation's real trust anchor, in this Rulebook and in `schema-meta.json`.
2. **Recognising Kela.** [Chapter 5](#5-trust-anchors) leaves it to the federation to admit only Kela's issuing service. A Relying Party can't yet see from the trust chain alone that an issuer may issue this type; a trust mark for it would let it.
3. **Attribute-based binding.** [Chapter 4](#4-attestation-usage) binds the attestation to its subject through `Hetu` and the name and date of birth, which TS11's `bindingType` can't express.

[ARF]: https://eudi.dev/latest/
[Topic 12]: https://eudi.dev/latest/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/
[European Digital Identity Regulation]: https://eur-lex.europa.eu/eli/reg/2014/910/oj/eng
[ETSI TS 119 472-1]: https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
[EC TS11]: https://github.com/eu-digital-identity-wallet/eudi-doc-standards-and-technical-specifications/blob/main/docs/technical-specifications/ts11-interfaces-and-formats-for-catalogue-of-attributes-and-catalogue-of-schemes.md
[PID Rulebook]: https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md
[VCT]: https://alennusperuste.todiste.fi/credentials/v3/PensionCredential
[SD-JWT VC]: https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/
[HAIP]: https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0.html
[OpenID4VCI]: https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html
[OpenID4VP]: https://openid.net/specs/openid-4-verifiable-presentations-1_0.html
[OpenID Federation]: https://openid.net/specs/openid-federation-1_0.html
[DIIP]: https://fidescommunity.github.io/DIIP/
[Token Status List]: https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
[OIDC]: https://openid.net/specs/openid-connect-core-1_0.html
[RFC 7519]: https://www.rfc-editor.org/rfc/rfc7519
[RFC 7800]: https://www.rfc-editor.org/rfc/rfc7800
[W3C SRI]: https://www.w3.org/TR/sri/
