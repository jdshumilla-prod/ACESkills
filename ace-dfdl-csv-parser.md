# ACE Skill: Build a DFDL Schema that Parses Comma-Separated (CSV) Data

## Purpose
Give an LLM everything it needs to author a **correct** IBM App Connect Enterprise (ACE)
**DFDL schema** (`.xsd`) that parses CSV text into a structured message tree, including:

- a **header row**,
- **quoted fields** (so embedded commas/newlines are not treated as delimiters),
- **multiple records** (unbounded),
- **validation rules**, and
- **comprehensive annotations**.

DFDL (Data Format Description Language) is a W3C-XML-Schema subset **plus** `dfdl:` annotations
that describe the *physical* layout of text/binary data. IBM DFDL ships as the DFDL parser
inside ACE, so a schema written to the OGF DFDL 1.0 rules parses and serializes CSV both in the
Toolkit test-parser and at runtime via the DFDL domain. Every property below is grounded in the
OGF/IBM DFDL specification and IBM's own CSV modeling guidance — **do not invent property names
or values.**

## When to use
Use this file whenever the request is: *"create a DFDL schema for ACE that parses CSV / delimited
data, with a header, quoted fields, and validation."*

---

## 1. Non-negotiable DFDL rules (memorize these)

| Rule | Requirement |
|------|-------------|
| **A DFDL schema IS an XML Schema** | Root is `<xs:schema>`; logical structure uses `xs:element`, `xs:complexType`, `xs:sequence`. Never use DTDs. |
| **DFDL namespace** | `xmlns:dfdl="http://www.ogf.org/dfdl/dfdl-1.0/"`. Annotations live in `<xs:appinfo source="http://www.ogf.org/dfdl/dfdl-1.0/">`. |
| **No built-in property defaults** | If a component needs a DFDL property, you MUST supply it — locally, via a referenced `dfdl:defineFormat`, or via the schema-level `dfdl:format` (which acts as the default for all objects). |
| **Text length model for CSV** | Fields are `dfdl:lengthKind="delimited"` (bounded by the separator/terminator), not fixed length. |
| **Field separator** | Set `dfdl:separator=","` on the **record's** `xs:sequence`, with `dfdl:separatorPosition="infix"`. |
| **Record separator** | Set `dfdl:separator="%NL;"` on the **file's** `xs:sequence`. `%NL;` is the DFDL newline character-class entity that matches **CRLF *or* LF** on parse. |
| **Repeating records** | Model with `maxOccurs="unbounded"` and `dfdl:occursCountKind="implicit"`. |
| **Quoted fields** | Handled by a `dfdl:defineEscapeScheme` referenced from the fields (see §3). |
| **Serialization newline** | `dfdl:outputNewLine="%CR;%LF;"` controls what `%NL;` writes back out. |

### DFDL string-literal entities you will use
| Entity | Meaning |
|--------|---------|
| `%NL;` | Newline character class — matches CR, LF, or CRLF on **parse**. |
| `%CR;` `%LF;` | Explicit carriage return / line feed (used for `outputNewLine`). |
| `%WSP*;` | Zero or more whitespace (handy for tolerant trimming). |
| `%ES;` | Empty string. |

---

## 2. Files to produce (deliverables the prompt asks for)

Target **application**: `dfdl-to-json-transformation`. Recommended layout:

```
dfdl-to-json-transformation/
├── .project                     # Eclipse/ACE project descriptor
├── application.descriptor        # ACE application descriptor
├── Contacts.xsd                  # 1) the DFDL schema (main deliverable)
├── sample-contacts.csv           # 2) sample CSV data
├── README.md                     # 3) documentation explaining the schema
└── validation-examples.md        # 4) valid + invalid samples & expected results
```
(Usage instructions = §7 of this document; fold them into `README.md`.)

> **Tip:** In production, DFDL schemas are often placed in a **shared library** so multiple flows
> can reference the same model. For this self-contained deliverable, keeping the `.xsd` inside the
> `dfdl-to-json-transformation` application is fine.

### 2a. `.project`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<projectDescription>
    <name>dfdl-to-json-transformation</name>
    <comment></comment>
    <projects></projects>
    <buildSpec>
        <buildCommand>
            <name>com.ibm.etools.mft.applib.applibbuilder</name>
            <arguments></arguments>
        </buildCommand>
        <buildCommand>
            <name>com.ibm.etools.msgbroker.tooling.messagebrokerprojectbuilder</name>
            <arguments></arguments>
        </buildCommand>
    </buildSpec>
    <natures>
        <nature>com.ibm.etools.msgbroker.tooling.applicationNature</nature>
        <nature>com.ibm.etools.msgbroker.tooling.messageBrokerProjectNature</nature>
    </natures>
</projectDescription>
```

### 2b. `application.descriptor`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ns2:appDescriptor xmlns:ns2="http://com.ibm.etools.mft.descriptor.app"
                   xmlns="http://com.ibm.etools.mft.descriptor.base">
    <references/>
</ns2:appDescriptor>
```

---

## 3. Quoting & escaping — the one decision that trips people up

The prompt asks for **both** quoted fields (`"`) **and** a backslash escape (`\`). In DFDL a
single escape scheme has **one** `dfdl:escapeKind`. The two choices are:

| `escapeKind` | Behaviour | Fits CSV? |
|--------------|-----------|-----------|
| `escapeCharacter` | One char escapes the **next** char (e.g. `\,`). | Partial — no `"…"` blocks. |
| `escapeBlock` | A **start/end pair** (e.g. `"` … `"`) makes everything between literal. | ✅ This is real CSV quoting. |

**Correct model for CSV:** use `escapeKind="escapeBlock"` with the double quote as both block
start and end, and the **backslash as the `escapeEscapeCharacter`** so a literal quote can appear
inside a quoted field (`"He said \"hi\""`). This satisfies *quote char = `"`* **and**
*escape char = `\`* in one valid scheme.

```xml
<dfdl:defineEscapeScheme name="CSV_EscapeScheme">
    <dfdl:escapeScheme
        escapeKind="escapeBlock"
        escapeBlockStart="&quot;"
        escapeBlockEnd="&quot;"
        escapeEscapeCharacter="\"
        extraEscapedCharacters=""
        generateEscapeBlock="whenNeeded"/>
</dfdl:defineEscapeScheme>
```

> **Schema Definition Error to avoid:** the `escapeEscapeCharacter` (or `escapeCharacter`) must
> **not** equal the first character of any in-scope `dfdl:separator`/`dfdl:terminator`. Backslash
> is neither `,` nor a newline, so `\` is safe here.

---

## 4. The DFDL schema — full annotated template

`Contacts.xsd` models the sample `name,title,phone,email` with a header + unbounded records:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:dfdl="http://www.ogf.org/dfdl/dfdl-1.0/"
           xmlns:tns="http://example.com/dfdl/contacts"
           targetNamespace="http://example.com/dfdl/contacts"
           elementFormDefault="unqualified">

  <!-- ============================================================= -->
  <!-- 1. DFDL default properties + escape scheme (schema scope)      -->
  <!-- ============================================================= -->
  <xs:annotation>
    <xs:appinfo source="http://www.ogf.org/dfdl/dfdl-1.0/">

      <!-- Reusable escape scheme for quoted CSV fields (see §3) -->
      <dfdl:defineEscapeScheme name="CSV_EscapeScheme">
        <dfdl:escapeScheme
            escapeKind="escapeBlock"
            escapeBlockStart="&quot;"
            escapeBlockEnd="&quot;"
            escapeEscapeCharacter="\"
            extraEscapedCharacters=""
            generateEscapeBlock="whenNeeded"/>
      </dfdl:defineEscapeScheme>

      <!-- Schema-wide defaults: every object inherits these unless overridden.
           These mirror the "general purpose" text-delimited defaults that the
           ACE New Message Model (CSV) wizard generates. -->
      <dfdl:format
          ref="tns:CSV_EscapeScheme"
          representation="text"
          encoding="UTF-8"
          encodingErrorPolicy="replace"
          byteOrder="bigEndian"
          lengthKind="delimited"
          lengthUnits="characters"
          occursCountKind="implicit"
          initiator="" terminator=""
          separator="" separatorPosition="infix"
          separatorSuppressionPolicy="anyEmpty"
          escapeSchemeRef="tns:CSV_EscapeScheme"
          textPadKind="none" textTrimKind="none"
          textStringJustification="left"
          textStringPadCharacter="%SP;"
          truncateSpecifiedLengthString="no"
          emptyValueDelimiterPolicy="both"
          nilValueDelimiterPolicy="none"
          nilKind="literalValue" nilValue="" useNilForDefault="no"
          textNumberRep="standard" textNumberJustification="right"
          textNumberCheckPolicy="lax" textStandardBase="10"
          textStandardZeroRep="0" textStandardInfinityRep="Inf"
          textStandardNaNRep="NaN" textStandardGroupingSeparator=","
          textStandardDecimalSeparator="." decimalSigned="yes"
          textZonedSignStyle="asciiStandard"
          leadingSkip="0" trailingSkip="0"
          alignment="1" alignmentUnits="bytes" fillByte="%#r20;"
          ignoreCase="no"
          outputNewLine="%CR;%LF;"
          documentFinalTerminatorCanBeMissing="yes"
          floating="no"/>
    </xs:appinfo>
  </xs:annotation>

  <!-- ============================================================= -->
  <!-- 2. Validation-constrained simple types                        -->
  <!-- ============================================================= -->
  <xs:simpleType name="NameType">
    <xs:restriction base="xs:string">
      <xs:minLength value="1"/>
      <xs:maxLength value="100"/>
    </xs:restriction>
  </xs:simpleType>

  <xs:simpleType name="TitleType">
    <xs:restriction base="xs:string">
      <xs:maxLength value="100"/>
    </xs:restriction>
  </xs:simpleType>

  <xs:simpleType name="PhoneType">
    <!-- digits, spaces, +, -, parentheses; 7–20 chars -->
    <xs:restriction base="xs:string">
      <xs:pattern value="[0-9+()\- ]{7,20}"/>
    </xs:restriction>
  </xs:simpleType>

  <xs:simpleType name="EmailType">
    <xs:restriction base="xs:string">
      <xs:pattern value="[^@\s]+@[^@\s]+\.[^@\s]+"/>
      <xs:maxLength value="254"/>
    </xs:restriction>
  </xs:simpleType>

  <!-- ============================================================= -->
  <!-- 3. Document root: one header record + unbounded data records   -->
  <!-- ============================================================= -->
  <xs:element name="Contacts" dfdl:lengthKind="implicit">
    <xs:complexType>
      <!-- Records are separated by a newline (CRLF or LF). The final
           record's trailing newline is allowed to be missing. -->
      <xs:sequence dfdl:separator="%NL;" dfdl:separatorPosition="infix"
                   dfdl:separatorSuppressionPolicy="anyEmpty">

        <!-- ---- Header row (column titles) ---- -->
        <xs:element name="Header" minOccurs="1" maxOccurs="1"
                    dfdl:lengthKind="implicit">
          <xs:complexType>
            <xs:sequence dfdl:separator="," dfdl:separatorPosition="infix"
                         dfdl:separatorSuppressionPolicy="anyEmpty">
              <xs:element name="Column" type="xs:string"
                          minOccurs="1" maxOccurs="unbounded"
                          dfdl:occursCountKind="implicit"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>

        <!-- ---- Data records (one per line) ---- -->
        <xs:element name="Record" minOccurs="0" maxOccurs="unbounded"
                    dfdl:occursCountKind="implicit" dfdl:lengthKind="implicit">
          <xs:complexType>
            <xs:sequence dfdl:separator="," dfdl:separatorPosition="infix"
                         dfdl:separatorSuppressionPolicy="anyEmpty">
              <xs:element name="name"  type="tns:NameType"/>
              <xs:element name="title" type="tns:TitleType"/>
              <xs:element name="phone" type="tns:PhoneType"/>
              <xs:element name="email" type="tns:EmailType"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>

      </xs:sequence>
    </xs:complexType>
  </xs:element>

</xs:schema>
```

### How this parses
Input:
```
name,title,phone,email
Ada Lovelace,Engineer,+1 (555) 123-4567,ada@example.com
"Grace, Hopper",Admiral,555-0000,grace@navy.mil
```
Logical tree (shown as XML):
```xml
<Contacts>
  <Header>
    <Column>name</Column><Column>title</Column>
    <Column>phone</Column><Column>email</Column>
  </Header>
  <Record>
    <name>Ada Lovelace</name><title>Engineer</title>
    <phone>+1 (555) 123-4567</phone><email>ada@example.com</email>
  </Record>
  <Record>
    <name>Grace, Hopper</name>   <!-- comma preserved via "…" quoting -->
    <title>Admiral</title><phone>555-0000</phone><email>grace@navy.mil</email>
  </Record>
</Contacts>
```

---

## 5. Sample CSV data (`sample-contacts.csv`)
```
name,title,phone,email
Ada Lovelace,Engineer,+1 (555) 123-4567,ada@example.com
Alan Turing,Cryptanalyst,555-0100,alan@example.org
"Grace, Hopper",Rear Admiral,555-0000,grace@example.mil
"Katherine \"KG\" Johnson",Mathematician,555-0199,katherine@example.gov
```
- Row 3 shows a field with an **embedded comma** kept intact by `"…"` quoting.
- Row 4 shows a **literal double quote** inside a quoted field, escaped with `\` (the
  `escapeEscapeCharacter`).

---

## 6. Validation

DFDL validation runs when validation is **on** (Toolkit test-parse "Validate" option, or the
parsing node's *Validate* property set to `Content and Value`). Facets in the schema then apply.

**Valid record**
```
Ada Lovelace,Engineer,+1 (555) 123-4567,ada@example.com
```
→ parses cleanly; `email` matches the pattern, `phone` matches `[0-9+()\- ]{7,20}`.

**Invalid — bad email** (no `@`)
```
Bob Smith,Clerk,555-0100,bob.example.com
```
→ validation error on `email`: value fails pattern `[^@\s]+@[^@\s]+\.[^@\s]+`.

**Invalid — empty name** (violates `minLength=1` on `NameType`)
```
,Clerk,555-0100,bob@example.com
```
→ validation error on `name`.

**Invalid — too few fields** (missing `email`)
```
Bob Smith,Clerk,555-0100
```
→ parse/validation error: the `Record` sequence expects 4 comma-separated fields.

> **Optional stricter check:** to enforce that every data row has exactly as many fields as the
> header, switch the header `Column` and record layout to `dfdl:occursCountKind="expression"`
> with `dfdl:occursCount="{ fn:count(../Header/Column) }"`. Keep the simpler `implicit` form
> unless the client specifically needs header/row arity enforcement.

---

## 7. Usage instructions (parsing CSV with this schema in ACE)

1. **Reference the model.** Place `Contacts.xsd` in the `dfdl-to-json-transformation` application
   (or a shared library the flow depends on).
2. **Parse in a flow.** On the input node (e.g. `FileInput`, `HTTPInput`, `MQInput`) set:
   - **Message domain** = `DFDL`
   - **Message model** = the `dfdl-to-json-transformation` project
   - **Message** = `{http://example.com/dfdl/contacts}Contacts` (target namespace + root element)
3. **Enable validation** (optional): set the node's *Validate* property to `Content and Value`
   to make the §4 facets fire.
4. **Access the data downstream** in ESQL via the `DFDL` domain, e.g.:
   ```esql
   DECLARE rec REFERENCE TO InputRoot.DFDL.Contacts.Record;
   WHILE LASTMOVE(rec) DO
       -- rec.name, rec.title, rec.phone, rec.email
       MOVE rec NEXTSIBLING NAME 'Record';
   END WHILE;
   ```
5. **Test without deploying:** right-click `Contacts.xsd` → **Test Parse Model…**, pick
   `sample-contacts.csv`, and inspect the logical tree in the DFDL test editor.
6. **Serialize back to CSV:** the same schema writes CSV out (DFDL is bidirectional);
   `dfdl:outputNewLine="%CR;%LF;"` and `generateEscapeBlock="whenNeeded"` control line endings
   and when quotes are re-added.

> **CSV → JSON note (matches the app name):** to turn the parsed tree into JSON, follow the
> Compute-node XML/tree→JSON pattern (establish the JSON domain, emit `Record` as a `JSON.Array`).
> The DFDL schema's only job is to *parse* the CSV into the structured tree that a Compute (or
> Mapping) node then converts.

---

## 8. Pre-flight validation checklist
- [ ] `xmlns:dfdl="http://www.ogf.org/dfdl/dfdl-1.0/"` and `appinfo source` match it exactly.
- [ ] A schema-level `dfdl:format` supplies defaults (encoding `UTF-8`, `lengthKind="delimited"`).
- [ ] Record sequence uses `dfdl:separator=","`; file sequence uses `dfdl:separator="%NL;"`.
- [ ] `%NL;` used for parsing (CRLF **or** LF); `outputNewLine="%CR;%LF;"` for serializing.
- [ ] Header modeled `minOccurs=1 maxOccurs=1`; records `maxOccurs="unbounded"` with
      `occursCountKind="implicit"`.
- [ ] One escape scheme, `escapeKind="escapeBlock"`, `"` start/end, `\` as
      `escapeEscapeCharacter`; it is **not** equal to `,` or newline.
- [ ] Validation facets present (email pattern, phone pattern, name minLength).
- [ ] Root element is qualified by `targetNamespace`; the parsing node's *Message* uses
      `{namespace}Contacts`.
- [ ] Deliverables created: `Contacts.xsd`, `sample-contacts.csv`, `README.md`,
      `validation-examples.md`.

## 9. Common errors this file prevents
| Symptom | Cause | Fix |
|---------|-------|-----|
| `Property 'X' not found / not set` | DFDL has no defaults; a needed property is missing | Supply it locally or in the schema-level `dfdl:format` (§4). |
| Embedded commas split a field | No escape scheme / quotes not modeled | Add the `escapeBlock` scheme and reference it (§3). |
| Only CRLF (or only LF) parses | Hard-coded `%CR;%LF;` as the record separator | Use `%NL;` for the record separator on parse. |
| Extra empty trailing record | Final newline handling | Keep `documentFinalTerminatorCanBeMissing="yes"` and `separatorSuppressionPolicy="anyEmpty"`. |
| Facets never fail on bad data | Validation is off | Set the node's *Validate* to `Content and Value`. |
| `Schema Definition Error: escape char equals separator` | `escapeEscapeCharacter` clashes with `,`/newline | Use `\` (as here), which does not collide. |
