# fhir-base-kotlin

This Kotlin/JVM library provides shared FHIR R4 types and serializers. The companion `fhir-kotlin` library builds resources such as `Observation` on top of these types.

## Changing extensions

- Check which type each new `Extension.value[x]` field resolves to. For example, `valueAnnotation` must use the FHIR `Annotation`. Kotlin's `kotlin.Annotation` compiles but requires a class discriminator absent from plain FHIR JSON. `ExtensionTest` checks for polymorphic and contextual types throughout the extension.
- Preserve the hidden `Extension` constructor signature for callers compiled against 0.2.3. The version constraint in [lib/build.gradle.kts](lib/build.gradle.kts) prevents older `fhir-kotlin` releases from supplying a second copy of the FHIR `Annotation` class.

## Checking serialization changes

Assert the affected field after decoding a fixture and again after a round trip. `ResourceTest` ignores unknown JSON keys and its helper only prints the results. Whole-object comparisons can miss data loss because `Extension.equals` compares only the URL and `Quantity.equals` ignores the unit.

When changing the custom serializers, check both JSON and BSON inputs.

- `DoubleSerializer` writes doubles but also accepts integers. See the fractional JSON and BSON `Int32` cases in `QuantityTest`.
- `InstantSerializer` writes strings but also accepts epoch milliseconds. In `PeriodTest`, the test helper `preDeserialize()` converts BSON dates to milliseconds before decoding.

Run `./gradlew :lib:test` from the repository root (`.\gradlew.bat :lib:test` on Windows). To focus on extensions, append `--tests fhir.base.kotlin.ExtensionTest`.
