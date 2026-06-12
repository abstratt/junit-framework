# Migration Notes

All 15 Cat-C deferrals and the `Javadoc.setMaxMemory` Cat-A deferral logged by `apply_migrations.py`
were applied as real rewrites and removed from this file. The entries below are the two remaining
scanner hits, confirmed as false positives.

## Confirmed false positives — `Test.setIncludes` from `PatternFilterable`, not `JacocoTaskExtension.includes`

The scanner matched `setIncludes(...)` against `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.includes`
(the only `includes` entry in the g94-to-PAPI-20260204 migration data). At both sites the receiver is an
`org.gradle.api.tasks.testing.Test` task, whose `setIncludes(Iterable<String>)` comes from
`org.gradle.api.tasks.util.PatternFilterable` and is not lazy-migrated in this distro pair.

### `junit-vintage-engine/junit-vintage-engine.gradle.kts`
- line 81 [Cat-A]: `setIncludes` — receiver is the `testWithoutJUnit4` task registered via `registering(Test::class)`; `Test.setIncludes` is `PatternFilterable` test-class filtering, not the Jacoco extension property
  - source: `		setIncludes(listOf("**/JUnit4VersionCheckTests.class"))`

### `platform-tests/platform-tests.gradle.kts`
- line 128 [Cat-A]: `setIncludes` — receiver is the `testWoodstox` task registered via `registering(Test::class)`; `Test.setIncludes` is `PatternFilterable` test-class filtering, not the Jacoco extension property
  - source: `		setIncludes(listOf("**/org/junit/platform/reporting/**"))`
