# Attestation Rulebook for attestations of type Pensioner's credential

| Version | Date | Status | Changes |
| --- | --- | --- | --- |
| 0.2 | 2026-12-08 | Draft, not accepted | Rewritten on the Attestation Rulebook template of the catalogue of attestations: governing framework (section 1.2), eligibility and identification (4.1, 4.2), several attestations (4.4), checks by a Relying Party (4.5), data minimisation (4.6), validity and revocation events with deadlines and status numbers (chapter 6), versions and changes (7.3), deviations (7.4). The trust anchor is final. The attestation type and its claims don't change. |
| 0.1 | 2026-12-06 | Superseded by version 0.2 | First draft. |

**Schema Provider:** Findynet Cooperative

**Governing framework:** the rules of the Findynet Network and of the Discount Eligibility
Ecosystem ([section 1.2](#12-governing-framework))

**Contact and feedback:**
[github.com/FindyFi/alennusperuste/issues](https://github.com/FindyFi/alennusperuste/issues)

**Security contact:** members of the Findynet Network report through the Network's incident
reporting. Anyone else reports privately to Findynet Cooperative through
[github.com/FindyFi/alennusperuste/security/advisories/new](https://github.com/FindyFi/alennusperuste/security/advisories/new),
not in a public issue.

**Machine-readable schema:** [`schema-meta.json`](schema-meta.json) (the `SchemaMeta` record of
[EC TS11], section 4.3)

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook specifies the attestation type *Pensioner's credential* (in Finnish *Todistus
Kelan eläkkeestä*, in Swedish *Intyg om pension från Kela*, in English *Kela Pension
Credential*), issued to a EUDI Wallet or another OpenID4VC wallet as an IETF SD-JWT VC. It
shows that the subject, a natural person, receives a pension paid by the Social Insurance
Institution of Finland (Kela), according to a pension decision of Kela in force when the
attestation was issued. Its main use is as grounds for a discount for pensioners, for example
in public transport or at a museum.

The attestation says only that a pension paid by Kela is in force. It doesn't say which
pension it is, how much it is, or why it was granted.

Whether a pension entitles the holder to a discount, and to which one, is the Relying Party's
decision. The attestation proves the fact; it grants nothing by itself.

A Pensioner's credential is a non-qualified electronic attestation of attributes (EAA). Only
Kela issues it ([section 5.2](#52-who-may-issue)). Kela is a public sector body responsible
for an authentic source, but it doesn't issue this type as an electronic attestation of
attributes issued by or on behalf of a public sector body (Pub-EAA) under Article 45f and
Annex VII of the [European Digital Identity Regulation].

The [SD-JWT VC Type Metadata][VCT] published at the `vct` URL in
[section 3.2](#32-sd-jwt-vc-based-encoding) carries the display information (names, colours,
claim labels in Finnish, Swedish and English, and card templates). This Rulebook adds the
rules the type metadata can't express: which claims are mandatory, which may or must be
selectively disclosable, who may receive and issue the attestation, holder binding, trust,
validity and revocation.

### 1.2 Governing framework

Kela, the only issuer of this type, is bound by the rules of the Findynet Network and of the
Discount Eligibility Ecosystem: the Network's rules through admission to the trust anchor of
[chapter 5](#5-trust-anchors), and the Ecosystem's rules as a participant of the Ecosystem.
The Ecosystem's rules build on the Network's.

Relying Parties that are participants of the Discount Eligibility Ecosystem are bound by the
same rules. Other Relying Parties are not: for them, the Relying Party requirements of this
Rulebook describe what a correct verification is, not a contractual obligation.

| Topic | Where the rule is |
| --- | --- |
| Who may become an issuer of this type, and how one is removed | [Section 5.2](#52-who-may-issue) (only Kela). Admission to and removal from the federation follow the Findynet Network's rules. |
| Identification of the subject at issuance | The Findynet Network's rules (electronic identification at assurance level substantial or high, Article 8 of the [European Digital Identity Regulation]). [Section 4.2](#42-identification-of-the-subject) adds how the subject is matched. |
| Revocation after a mis-issuance or a compromise of a signing key | The Findynet Network's rules. [Section 6.3](#63-when-an-attestation-is-revoked) adds deadlines; [section 7.4](#74-deviations) explains why attestations without `status` can't be revoked. |
| Reporting security incidents | The Findynet Network's and the Discount Eligibility Ecosystem's rules. Others: the Security contact above. |
| Issuance and presentation protocols, interoperability profile | The Findynet Network's interoperability profile. [Section 3.2](#32-sd-jwt-vc-based-encoding) specifies this type's encoding. |
| Trust infrastructure, registration and key rotation | The Findynet Network's rules (its trust registry). [Chapter 5](#5-trust-anchors) specifies how the issuer is found and verified. |
| Complaints and disputes between participants | The Discount Eligibility Ecosystem's and the Findynet Network's dispute resolution. |
| Changes to this Rulebook | [Section 7.3](#73-versions-and-changes) |

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in RFC
2119, i.e., to indicate requirements, recommendations and options specified in this document.
In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a
requirement that is not mandated by this document, but, for instance, by an external document.
The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are'
are intended as statements of fact.

### 1.4 Terminology

This document uses the terminology of the [ARF]. In addition:

- **Kela:** the Social Insurance Institution of Finland (Kansaneläkelaitos,
  Folkpensionsanstalten).
- **Pension decision:** Kela's decision to pay the subject a pension. A decision can be
  open-ended, as for an old-age pension, or end on a date, as for a disability pension granted
  as a fixed-term rehabilitation benefit.
- **Personal identity code:** the Finnish personal identity code (henkilötunnus,
  personbeteckning) assigned in the Population Information System.
- **Findynet Network:** the trust network whose trust registry is the trust anchor of
  [chapter 5](#5-trust-anchors). Its rules bind its members.
- **Discount Eligibility Ecosystem:** the trust ecosystem, within the Findynet Network, of
  organisations that issue or accept attestations of a person's eligibility for discounts.
  Its rules bind its participants.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attributes are flat and few, so that a Relying Party can ask for exactly what it needs to
decide on a discount and nothing more. `Voimassa` answers the question; `Muodostettu` tells how
recent the answer is. The identifying attributes exist only so that a Relying Party can link
the attestation to the person in front of it ([section 4.3](#43-holder-binding)): `Hetu`
because Kela's records are keyed by it, and the optional name and date of birth because a
Relying Party can compare them with a PID or an identity document without processing the
personal identity code.

The attributes about the pension have Finnish names. The optional attributes about the
subject's name and date of birth are those of the [PID Rulebook], under the same names, so that
a Relying Party can compare them with a PID.

*Date* is an ISO 8601 full date (`YYYY-MM-DD`). Dates are in Finnish time. Text values are as
in the Population Information System; there are no language variants.

`Voimassa` is derived: it is `true` when Kela's records show a pension decision in force for
the subject at the moment of issuance. An issuer never issues it as `false`.

Regarding ARB_12 of [Topic 12]: an attestation of this type is a non-qualified EAA, so it SHALL
NOT carry the `category` claim. [ETSI TS 119 472-1] reserves that claim for QEAA and PuB-EAA
(requirement EAA-5.2.2.1-01).

### 2.2 Mandatory attributes

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `Hetu` | The subject's personal identity code. | string | Kela's records, as matched at identification ([section 4.2](#42-identification-of-the-subject)) | `131052-308T` |
| `Voimassa` | Whether the subject's pension decision is in force. It SHALL be `true`: an issuer SHALL NOT issue an attestation of this type to a person who has no pension decision in force. | boolean | Kela's pension decisions | `true` |
| `Muodostettu` | The date on which the attestation was issued. It SHALL be the date of `iat` ([section 2.5](#25-mandatory-metadata)). Wallets show it on the card, so that the holder and a Relying Party can see how recent the attestation is. | Date | The issuer's clock | `2026-12-08` |

### 2.3 Optional attributes

An issuer MAY include these attributes. A Relying Party asks for them to compare the subject
with a PID or an identity document without asking for `Hetu`.

| Data Identifier | Definition | Data type | Source | Example value |
| --- | --- | --- | --- | --- |
| `name` | The subject's full name. | string | Population Information System, through Kela's records | `Maija Liisa Meikäläinen` |
| `given_name` | All of the subject's first names, as in the [PID Rulebook]. | string | Population Information System, through Kela's records | `Maija Liisa` |
| `family_name` | The subject's surname(s), as in the [PID Rulebook]. | string | Population Information System, through Kela's records | `Meikäläinen` |
| `birth_date` | The subject's date of birth, as in the [PID Rulebook]. | Date | Population Information System, through Kela's records | `1952-10-13` |

### 2.4 Conditional attributes

None. Every attribute is either always present or present at the issuer's choice.

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct` | The attestation type, see [section 3.2](#32-sd-jwt-vc-based-encoding). | URI | `https://alennusperuste.todiste.fi/credentials/v3/PensionCredential` |
| `iss` | The issuer: the URI of the technical service that issues the attestation, not a general URI of Kela such as its website. It SHALL be that service's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). | URI | `https://credentials.kela.example` |
| `iat` | When the attestation was issued. | number (seconds since the epoch) | `1796716800` |

### 2.6 Optional metadata

| Data Identifier | Definition | Data type | Example value |
| --- | --- | --- | --- |
| `vct#integrity` | Integrity hash of the type metadata ([W3C SRI]). It SHOULD be present. | string | `sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=` |
| `cnf` | The public key the attestation is bound to, if the issuer binds it ([section 4.3](#43-holder-binding)). | JWK | `{"jwk": {"kty": "EC", "crv": "P-256", …}}` |
| `fed` | The issuer's Entity Identifier in the federation of [chapter 5](#5-trust-anchors). If present, it SHALL equal `iss`. | URI | `https://credentials.kela.example` |
| `nbf` | Start of validity. | number | `1796716800` |
| `jti` | Identifier of the attestation. | string | `urn:uuid:5d2f8a1c-3e7b-4c9d-a6f0-81b4e2c7d935` |
| `status` | Status information for revocation ([section 6.2](#62-revocation-model)). | object | `{"status_list": {"idx": 4182, "uri": "https://credentials.kela.example/status/1"}}` |

### 2.7 Conditional metadata

| Data Identifier | Definition | Data type | Presence condition | Example value |
| --- | --- | --- | --- | --- |
| `exp` | End of validity ([section 6.1](#61-validity-period)). | number | Present if the pension decision ends on a date, and then no later than the end of that date. MAY be absent if the decision is open-ended. | `1830290399` |

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version of the Rulebook doesn't define an ISO/IEC 18013-5 (mdoc) encoding.

### 3.2 SD-JWT VC-based encoding

An attestation of this type SHALL be an SD-JWT VC as specified in [SD-JWT VC], with the JWT
header `typ` `dc+sd-jwt`. It is issued over [OpenID4VCI] and presented over [OpenID4VP].

This Rulebook deliberately doesn't require the SD-JWT VC profile of [HAIP] (ARB_01b). HAIP is a
profile for high-assurance credentials. An attestation of this type is a non-qualified EAA,
issued at the level of security of the catalogue record, and it isn't necessarily device-bound
([section 4.3](#43-holder-binding)).

The Verifiable Credential Type is:

```text
https://alennusperuste.todiste.fi/credentials/v3/PensionCredential
```

The URL is unique by construction (ARB_05), and the [Type Metadata][VCT] it resolves to doesn't
change: changes are published as a new version under a new URL
([section 7.3](#73-versions-and-changes)). The type metadata's SHA-256 integrity value is
`sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=`. The earlier versions
`credentials/v1/PensionCredential` and `credentials/v2/PensionCredential` are superseded and
have no Rulebook.

Each attribute of chapter 2 is encoded as a top-level claim of the same name, except
`birth_date`, which is encoded as `birthdate`, as in the [PID Rulebook].

#### Selective disclosure

Following ARB_30:

- The claims that identify the subject (`Hetu`, `name`, `given_name`, `family_name` and
  `birthdate`) SHALL be selectively disclosable. The holder can then prove that they receive a
  pension without revealing who they are.
- `Voimassa` and `Muodostettu` MAY be selectively disclosable, at the issuer's choice.
- The metadata of sections 2.5 to 2.7 SHALL NOT be selectively disclosable, as [SD-JWT VC]
  requires for `iss`, `nbf`, `exp`, `cnf`, `vct`, `vct#integrity` and `status`. The same
  applies to `iat` and `fed`. `jti` is the exception: it MAY be selectively disclosable,
  because an attestation identifier lets Relying Parties link presentations.

#### Claims

| Data Identifier | Claim name | Encoding | Reference | Disclosable |
| --- | --- | --- | --- | --- |
| `Hetu` | `Hetu` | string | Private name (ARB_06b). The personal identity code, in the form the Population Information System gives it, such as `131052-308T`. The PID's `personal_administrative_number` carries the same value for a Finnish person. | MUST |
| `Voimassa` | `Voimassa` | boolean | Private name (ARB_06b). Always `true`. | MAY |
| `Muodostettu` | `Muodostettu` | string, `YYYY-MM-DD` | Private name (ARB_06b) | MAY |
| `name` | `name` | string | [OIDC], section 5.1 | MUST |
| `given_name` | `given_name` | string | [OIDC], section 5.1 | MUST |
| `family_name` | `family_name` | string | [OIDC], section 5.1 | MUST |
| `birth_date` | `birthdate` | string, `YYYY-MM-DD` | [OIDC], section 5.1; as in the [PID Rulebook] | MUST |
| `vct` | `vct` | string | [SD-JWT VC] | MUST NOT |
| `vct#integrity` | `vct#integrity` | string | [SD-JWT VC] | MUST NOT |
| `iss` | `iss` | string | [RFC 7519], section 4.1.1 | MUST NOT |
| `iat` | `iat` | number | [RFC 7519], section 4.1.6 | MUST NOT |
| `nbf` | `nbf` | number | [RFC 7519], section 4.1.5 | MUST NOT |
| `exp` | `exp` | number | [RFC 7519], section 4.1.4 | MUST NOT |
| `jti` | `jti` | string | [RFC 7519], section 4.1.7 | MAY |
| `cnf` | `cnf` | object | [RFC 7800] | MUST NOT |
| `fed` | `fed` | string | Private name (ARB_06b). The issuer's OpenID Federation Entity Identifier, as [DIIP] uses it. | MUST NOT |
| `status` | `status` | object | [Token Status List] | MUST NOT |

Issuers SHALL NOT add claims about the subject other than those of chapter 2, such as the kind
or amount of the pension. Relying Parties SHALL ignore claims they don't understand.

#### Example

The repository's [example payload](../../../examples/sd-jwt-vc/pensioncredential-v3-payload.json)
and [SD-JWT VC](../../../examples/sd-jwt-vc/pensioncredential-v3.jwt) show an issued
attestation from a demonstration issuer. The claims before signing, for an open-ended pension
decision:

```json
{
  "vct": "https://alennusperuste.todiste.fi/credentials/v3/PensionCredential",
  "vct#integrity": "sha256-+3DR1JgXsWf3mO0yxhUn9U6nDcjsKSg8uTRupk+3Sx4=",
  "iss": "https://credentials.kela.example",
  "iat": 1796716800,
  "status": {
    "status_list": { "idx": 4182, "uri": "https://credentials.kela.example/status/1" }
  },
  "Hetu": "131052-308T",
  "Voimassa": true,
  "Muodostettu": "2026-12-08"
}
```

`131052-308T` is a test personal identity code published by the Digital and Population Data
Services Agency, not that of a real person.

### 3.3 W3C Verifiable Credentials Data Model-based encoding

This version of the Rulebook doesn't define a W3C VCDM encoding.

## 4 Attestation issuance and usage

### 4.1 Eligibility

An attestation of this type is issued only to a natural person for whom Kela's records show a
pension decision in force on the day of issuance. Eligibility follows from Kela's pension
decision alone; issuing the attestation involves no further judgement. The attestation doesn't
distinguish between the kinds of pension Kela pays.

### 4.2 Identification of the subject

The issuer identifies and authenticates the person receiving the attestation as the governing
framework requires (section 1.2): with electronic identification at assurance level
substantial or high. In addition:

- The issuer SHALL take `Hetu` from that identification and SHALL find the pension decision in
  Kela's records by that personal identity code.
- The issuer SHALL issue the attestation only to the subject. This version doesn't define
  issuing to a guardian or a person authorised to act for the subject
  ([Annex A](#annex-a-open-issues)).

### 4.3 Holder binding

Holder binding is optional, and the catalogue record says `bindingType` `none`.

- An issuer MAY bind the attestation to a key of the Wallet Unit with a `cnf` claim, for example
  because a wallet refuses unbound credentials. If it does, the key SHALL be one whose
  possession the Wallet Unit proved during issuance ([OpenID4VCI] proof of possession). The
  key doesn't need to be in a certified secure element.
- A Relying Party SHALL NOT reject an attestation of this type only because it has no `cnf`, or
  because it is presented without a Key Binding JWT.

The reasons are:

- **Portability.** The holder should be able to move the attestation from one wallet to
  another. A device-bound attestation can't be moved, only issued again, and a long-lived
  attestation ([section 6.1](#61-validity-period)) is meant to be kept.
- **Presentation by a third party.** The subject isn't always the one who presents the
  attestation. For example, a relative or a carer may buy a discounted ticket for a pensioner.
  This is intended.

The subject is identified by attributes instead: `Hetu`, and the name and date of birth if the
issuer includes them. A Relying Party that needs to know that the attestation belongs to the
person in front of it SHALL request such attributes and check them against the person's
identity in some other way, for example against a PID presented in the same transaction (its
`personal_administrative_number`, or its `family_name`, `given_name` and `birth_date`), or
against an identity document. A holder who withholds them presents a bearer credential, which
proves only that some person receives a pension from Kela.

This attribute-based binding can't be expressed in the catalogue record: TS11's `bindingType`
values `claim`, `key` and `biometric` are forms of cryptographic or biometric binding.

An attestation of this type is not cryptographically bound to another attestation, such as a
PID: there is no approved method for that yet.

### 4.4 Several attestations and re-issuance

- A subject MAY hold several valid attestations of this type at once, for example in several
  wallets. An issuer MAY issue a batch of attestations at once, so that presentations can't be
  linked by the attestation; each then has its own `jti` and status index, if present.
- When the subject asks again, the issuer issues a new attestation from its records on that
  day. It doesn't revoke the earlier ones, because they state the same fact.
- When a pension decision ends, the issuer SHALL revoke every attestation of the subject that
  carries `status` and is still valid ([section 6.3](#63-when-an-attestation-is-revoked)).
- A holder who loses a device obtains a new attestation as above, and MAY ask for the
  attestations on the lost device to be revoked
  ([section 6.4](#64-revocation-at-the-holders-request)).

### 4.5 Verification by a Relying Party

In addition to verifying the presentation and the issuer
([section 5.3](#53-verifying-the-issuer)), a Relying Party:

- SHALL check that `vct` is the URL of [section 3.2](#32-sd-jwt-vc-based-encoding) and that
  `Voimassa` is `true`;
- SHALL reject an attestation whose `exp` has passed;
- SHOULD check the status of an attestation that carries `status`
  ([section 6.5](#65-status-publication));
- MAY refuse an attestation whose `iat` is older than a limit it sets
  ([section 6.1](#61-validity-period));
- SHALL request identifying attributes, and check them, only when it needs to link the
  attestation to the person in front of it ([section 4.3](#43-holder-binding)).

A valid attestation lets the Relying Party conclude that Kela had a pension decision in force
for the subject on the date of `Muodostettu` and, if its status is valid, that Kela hasn't
recorded its end since. It doesn't tell which pension it is, or whether the holder is the
subject unless the Relying Party has checked that.

A Relying Party SHALL reject an attestation whose issuer it can't verify
([section 5.3](#53-verifying-the-issuer)). When the status can't be fetched, section 6.5
applies.

### 4.6 Data minimisation

- To grant a discount to whoever presents the attestation, a Relying Party SHOULD request only
  `Voimassa`, and `Muodostettu` if it limits the age of attestations.
- To link the attestation to the person in front of it, a Relying Party SHOULD request the
  name and date of birth and compare them with a PID or an identity document, rather than
  `Hetu`.
- The personal identity code is personal data whose processing national law restricts (in
  Finland, section 29 of the Data Protection Act 1050/2018). A Relying Party SHALL request
  `Hetu` only when it needs to identify the subject uniquely and is entitled to process the
  personal identity code.

This Rulebook places no restriction on which Relying Parties may request the attestation.

## 5 Trust anchors

### 5.1 Trust model

Trust in issuers of this attestation type is established with [OpenID Federation]. The trust
anchor is `https://findy.trustregistry.eu`.

- An issuer SHALL be an entity in that federation, with a trust chain that resolves from its
  Entity Identifier to the trust anchor. Its Entity Identifier SHALL be the `iss` of the
  attestations it issues.
- The issuer SHALL publish an Entity Configuration at `/.well-known/openid-federation` under
  its Entity Identifier, with `authority_hints` leading to the trust anchor. Its `metadata`
  SHALL include `openid_credential_issuer`, whose `jwks` contains the key that signs the
  attestation, identified by the `kid` of the attestation's JWT header. It SHOULD also include
  the same keys in `vc_issuer.jwks`, where [DIIP] looks for them.
- The issuer SHOULD add the `fed` claim to its attestations.
- An issuer MAY also publish `/.well-known/jwt-vc-issuer` metadata with the same keys, for
  wallets that don't support OpenID Federation. That metadata doesn't establish trust in the
  issuer.

In the catalogue of attestations, this trust model is recorded as a `TrustAuthority` with
`frameworkType` `openid_federation` ([EC TS11], section 4.3.3).

### 5.2 Who may issue

Only Kela SHALL issue attestations of this type. The trust anchor, or an intermediate
authority under it, SHALL admit an issuer of this type only if it is Kela's issuing service.

A Relying Party can't yet tell from the trust chain alone that an issuer may issue this type
([Annex A](#annex-a-open-issues)).

If Kela's issuing service is removed from the federation, its trust chain no longer resolves,
and Relying Parties reject its attestations ([section 5.3](#53-verifying-the-issuer)),
including those already issued.

### 5.3 Verifying the issuer

A Relying Party SHALL verify the attestation's signature with a key it has obtained through a
valid trust chain from the issuer's Entity Identifier (`iss`) to the trust anchor of
[section 5.1](#51-trust-model), and SHALL reject an attestation whose issuer has no valid trust
chain.

## 6 Validity and revocation

### 6.1 Validity period

An attestation is valid from `iat`, or from `nbf` if present.

An attestation of a pension decision that ends on a date SHALL have an `exp` no later than the
end of that date. An attestation of an open-ended pension decision is long-lived by default: it
has no `exp`, and it stays valid until it is revoked or replaced. A pension decision of that
kind rarely ends, and a holder should be able to keep the attestation.

A Relying Party that needs a more recent proof, for example because it grants a benefit for a
long period, MAY refuse an attestation whose `iat` is older than a limit it sets. It SHOULD
then tell the holder the limit and why it needs a recent proof, for example in the terms of
the benefit and in the message it shows when it refuses an attestation. The holder can then
obtain a new attestation from the issuer.

### 6.2 Revocation model

An issuer MAY make its attestations revocable with a `status` claim referring to an
[IETF Token Status List][Token Status List]. Suspension is not used.

An attestation without `status` can't be revoked; its `exp`, if any, and the age limits
Relying Parties may set ([section 6.1](#61-validity-period)) are then the only limits on its
use. [Section 7.4](#74-deviations) explains why this version allows that.

This type is a non-qualified EAA, so the requirement for PID, QEAA and PuB-EAA to choose
between short-lived and revocable attestations doesn't apply.

### 6.3 When an attestation is revoked

Revocation applies only to attestations that carry `status`. Each deadline counts from the
moment the issuer records or learns of the event.

| Event | Action | Decided by | Takes effect within |
| --- | --- | --- | --- |
| The fact the attestation proves ends or changes | Revoke, if the pension decision ends before the attestation's `exp`, or at all if the attestation has no `exp`. | Kela, by its pension decision | 7 days |
| The attestation was issued with wrong data or to the wrong person | Revoke | The issuer | 3 business days |
| The issuer's signing key is compromised | Revoke every attestation signed with the key; the issuer MAY re-issue them with a new key. Whether or not the attestations carry `status`, the issuer SHALL notify the trust registry of the trust anchor ([section 5.1](#51-trust-model)) within 24 hours. | The issuer | 24 hours |
| The holder asks for revocation | Revoke the attestations the holder names | The issuer, on the holder's request | 3 business days |
| The holder's key or device is lost or compromised | Revoke, on the holder's request ([section 6.4](#64-revocation-at-the-holders-request)) | The issuer, on the holder's request | 3 business days |
| The issuer loses the right to issue this type | No revocation: its attestations fail verification once its trust chain ends ([section 5.2](#52-who-may-issue)). | The trust anchor, under the Findynet Network's rules | When the trust chain ends |

### 6.4 Revocation at the holder's request

The holder MAY ask the issuer to revoke attestations issued to them, through the channel the
issuer provides, authenticating as at issuance ([section 4.2](#42-identification-of-the-subject)),
so a lost device doesn't prevent the request. This version doesn't define requests made on the
holder's behalf.

Deleting an attestation from a wallet doesn't revoke it.

### 6.5 Status publication

These values apply to attestations that carry `status`.

| Measure | Value |
| --- | --- |
| From a revocation decision to the published status | 24 hours |
| Maximum age of a status list an issuer publishes | 24 hours |
| Maximum age of a status list a Relying Party may rely on | 7 days |

A Relying Party MAY rely on a status list up to 7 days old, based on its own risk assessment and
requirements. When it can't fetch the status and holds no list that recent, it decides on its
own risk assessment whether to accept the attestation; an attestation of this type is grounds
for a discount, not proof of identity.

## 7 Compliance and change

### 7.1 Legal category and applicable law

- **Legal category:** non-qualified electronic attestation of attributes under the
  [European Digital Identity Regulation]. Registration in the catalogue of attestations is
  optional for this category ([EC TS11], section 4.1).
- **Applicable law:** section 29 of the Finnish Data Protection Act (1050/2018) restricts
  processing the personal identity code, and so who may request `Hetu`
  ([section 4.6](#46-data-minimisation)).

### 7.2 Catalogue record

The `SchemaMeta` record in [`schema-meta.json`](schema-meta.json) follows the data model of
[EC TS11], Annex A.2.

| `SchemaMeta` field | Value | Defined in |
| --- | --- | --- |
| `version` | `0.2.0` | The table of versions |
| `attestationLoS` | `iso_18045_basic` | [Section 4.3](#43-holder-binding): the attestation isn't necessarily bound to a secure device |
| `bindingType` | `none` | [Section 4.3](#43-holder-binding) |
| `supportedFormats` | `dc+sd-jwt` | [Chapter 3](#3-attestation-encoding) |
| `schemaURIs` | `https://alennusperuste.todiste.fi/credentials/v3/PensionCredential` | [Section 3.2](#32-sd-jwt-vc-based-encoding) |
| `trustedAuthorities` | `openid_federation`, `https://findy.trustregistry.eu` | [Section 5.1](#51-trust-model) |

### 7.3 Versions and changes

- This Rulebook is versioned *major.minor*. Versions before 1.0 are drafts; 1.0 is the first
  accepted version. The `version` of the catalogue record is the Rulebook version with a patch
  number.
- A change that existing Relying Parties would misread needs a new version of the attestation
  type, published under a new `vct` URL: removing or renaming a claim, changing its meaning or
  encoding, or making an optional claim mandatory. Other changes to the rules, such as adding
  an optional claim to chapter 2 or changing a deadline, need only a new Rulebook version.
- Changes are proposed through the contact address above and decided by the Schema Provider.
  Within the Discount Eligibility Ecosystem they follow the Ecosystem's change process, which
  sets the notice participants get before a change takes effect.
- Attestations of a superseded type version stay valid and verifiable until they expire or are
  revoked. Earlier Rulebook versions stay published at their URLs.

### 7.4 Deviations

- **Revocation is optional, unlike in the governing framework.** The Findynet Network's rules
  require an issuer to revoke attestations after a compromise of its signing key, when the
  issuing process is found vulnerable, and on the holder's request, unless the attestation is
  valid for at most 24 hours. This Rulebook lets the issuer leave out `status`
  ([section 6.2](#62-revocation-model)), and such attestations can't be revoked. The reason:
  the attestation proves a fact that rarely changes and is used as grounds for a discount, so
  this version leaves the cost of operating a status list to the issuer's choice. The issuer
  still notifies the trust registry of a key compromise
  ([section 6.3](#63-when-an-attestation-is-revoked)), and Relying Parties can limit the age of
  attestations they accept ([section 6.1](#61-validity-period)).
- **Holder binding.** TS11's `bindingType` can't express the attribute-based binding of
  [section 4.3](#43-holder-binding); the catalogue record says `none`.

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

1. **Recognising Kela.** [Section 5.2](#52-who-may-issue) leaves it to the federation to admit
   only Kela's issuing service. A Relying Party can't yet see from the trust chain alone that an
   issuer may issue this type; a trust mark for it would let it.
2. **Governing framework documents.** The rules of the Findynet Network and of the Discount
   Eligibility Ecosystem are not yet published. Section 1.2 will name the documents, their
   versions and clauses, with links, once they are.
3. **Acting for the subject.** This version defines neither issuing to nor revocation requests
   from a guardian or a person authorised to act for the subject
   ([sections 4.2](#42-identification-of-the-subject) and
   [6.4](#64-revocation-at-the-holders-request)).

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
