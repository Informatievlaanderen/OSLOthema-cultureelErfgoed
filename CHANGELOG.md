# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Event AP: Add `ap-definition-nl` to TypeTechniek
- Basisregistratie Impl: Classes Geboorte and Overlijden with attribute datum, and relationships Persoon -- heeftGeboorte --> Geboorte and Persoon -- heeftOverlijden --> Overlijden
- Basisregistratie Impl: Superclasses of MaterieelMensgemaaktDing (MaterieelDing, MensgemaaktDing), MaterieelObject (MaterieelDing) and Classificatie (Toekenning)

### Changed

- Vocabulary: Relationships: heeftComponent, afgeleidVan, isVertalingVan, isGeassocieerdMet, bestaatUit, gebaseerdOp
- Vocabulary: PascalCase and CamelCase
- Vocabulary: Replace abbreviations
- Vocabulary: Reassigned ranges of certain properties
- Vocabulary: Replace http://schema.org with https://schema.org
- Vocabulary: Add missing dot at end of sentences
- Vocabulary: Labels must only contain alphabetical characters: 'Informatie-object', 'Publicatie-expressie', 'Crm-entiteit', 'Curatie-activiteit', 'toegekendDoor(string)'
- Event AP: Reassigned ranges of certain properties
- Event AP: PascalCase and CamelCase
- Event AP: Replace abbreviations
- Event AP: Add missing dot at end of sentences
- Event AP: Overview diagram
- Event AP: Replace http://schema.org with https://schema.org
- Event AP: Remove empty `ap-usage-note` values
- Object AP: Reassigned ranges of certain properties
- Object AP: Relationship ComplexWerk -- heeftComponent --> Werk
- Object AP: Relationship ConceptueelDing -- heeftComponent --> ConceptueelDing
- Object AP: Relationship Werk -- afgeleidVan --> Werk
- Object AP: Relationship InformatieObject -- omvat --> InformatieObject
- Object AP: Relationship TaalObject -- IsVertalingVan --> TaalObject
- Object AP: Relationship OntwerpOfProcedure -- IsGeassocieerdMet --> OntwerpOfProcedure
- Object AP: Relationship MaterieelDing -- bestaatUit --> MaterieelDing
- Object AP: Relationship Recht -- gebaseerdOp --> Rechtsgrond
- Object AP: Overview diagram
- Object AP: PascalCase and CamelCase
- Object AP: Replace abbreviations
- Object AP: Add missing dot at end of sentences
- Object AP: Replace http://schema.org with https://schema.org
- Object AP: Remove empty `ap-usage-note` values
- Basisregistratie Impl: PascalCase and CamelCase
- Basisregistratie Impl: Replace abbreviations
- Basisregistratie Impl: Add missing dot at end of sentences
- Basisregistratie Impl: Replace http://schema.org with https://schema.org
- Basisregistratie Impl: Remove empty `ap-usage-note` values
- Basisregistratie Impl: Fix URIs of MaterieelObject, SymbolischObject, Set, Eenheid, Grootheid and Verwerving.overgedragenVan
- Basisregistratie Impl: Example Kasteeldomein Rubenskasteel: fix QUDT URIs, GML and dcterms:references
- Basisregistratie Impl: Add missing tags `baseURI`, `ap-label-nl` and `package`
- Basisregistratie Impl: Examples Reynaert de Vos: use key Identificator.toegekendDoorString
- Basisregistratie Impl: Examples: remove empty objects and values, add missing prefixes `rico` and `xsd`, use http:// for QUDT URI
- Basisregistratie Impl: Examples: use the new keys Moment.inEdtf, Periode.inEdtf and Edtf
- Basisregistratie Impl: Example Reuzenommegang Mechelen: replace non-existent names Gebeurtenis.locatie, Informatieobject.drager and Voorstelling
- Basisregistratie Impl: Examples Reynaert de Vos, Expo Design with a Smile and Reuzenommegang Mechelen: correct dates that are not valid EDTF
- Basisregistratie Impl: Replace "TO DO" with a definition for TypeRecht, TypeDimensie and TypeBeschrijving, and remove their "TO DO" usage notes
- Basisregistratie Impl: Correct usage note of MaterieelMensgemaaktDing

### Removed

- Vocabulary: empty tags `ap-usageNote-nl`
- Basisregistratie Impl: Persoon.geboortedatum and Persoon.sterfdatum (replaced by heeftGeboorte and heeftOverlijden)
- Basisregistratie Impl: Duplicate attribute Agent.heeft (the relationship Agent -- heeft --> Recht stays)
- Basisregistratie Impl: Package Test
