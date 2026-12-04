# SPDE Commit Review Bundle

Per-commit exports for the six requested commits, in the supplied order. Original chunk contents and per-commit coverage manifests are included below.


## Commit `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`
- **Target commit:** `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`
- **Total chunks:** 1
- **Changed paths:** 2
- **Diff files exported:** 2
- **Paths excluded:** 0

## Commit information

- **Commit:** `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:07:47-05:00
  - **Message:** Protect financial catalog configuration  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 6604
- Files covered:
  - `apps/api/src/providers/financial/financial-catalog.test.ts`
  - `apps/api/src/providers/financial/financial-catalog.ts`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`
Chunk: 0001 of 0001

## Commit metadata and file summary

Selection: latest commit `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`

### Commit information

- **Commit:** `3092a3fc771810b6afe2dd7b8b6a6e4c17461bfa`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:07:47-05:00
- **Message:**

  Protect financial catalog configuration
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `A` - `apps/api/src/providers/financial/financial-catalog.test.ts`
- `M` - `apps/api/src/providers/financial/financial-catalog.ts`

### Change statistics
``text
 .../providers/financial/financial-catalog.test.ts  | 109 +++++++++++++++++++++
 .../src/providers/financial/financial-catalog.ts   |  15 +--
 2 files changed, 111 insertions(+), 13 deletions(-)
 create mode 100644 apps/api/src/providers/financial/financial-catalog.test.ts
``

### Excluded paths
None.

## Diff: A - apps/api/src/providers/financial/financial-catalog.test.ts

```diff
diff --git a/apps/api/src/providers/financial/financial-catalog.test.ts b/apps/api/src/providers/financial/financial-catalog.test.ts
new file mode 100644
index 0000000000000000000000000000000000000000..3793744c52ead21d33b9f51b0baf64944000b9a3
--- /dev/null
+++ b/apps/api/src/providers/financial/financial-catalog.test.ts
@@ -0,0 +1,109 @@
+import { describe, expect, it } from "vitest";
+import { prisma } from "../../lib/prisma.js";
+import { ensureSecMetricCatalog } from "./financial-catalog.js";
+
+describe("ensureSecMetricCatalog", () => {
+  it("preserves existing definition and mapping configuration", async () => {
+    const mappingWhere = {
+      provider_sourceNamespace_sourceMetric_sourceUnit: {
+        provider: "SEC_EDGAR",
+        sourceNamespace: "us-gaap",
+        sourceMetric: "RevenueFromContractWithCustomerExcludingAssessedTax",
+        sourceUnit: "*",
+      },
+    };
+
+    await prisma.$transaction((tx) => ensureSecMetricCatalog(tx));
+
+    const originalDefinition =
+      await prisma.financialMetricDefinition.findUniqueOrThrow({
+        where: { key: "revenue" },
+      });
+    const originalMapping =
+      await prisma.financialMetricMapping.findUniqueOrThrow({
+        where: mappingWhere,
+      });
+    const alternateDefinition =
+      await prisma.financialMetricDefinition.findUniqueOrThrow({
+        where: { key: "debt" },
+        select: { id: true },
+      });
+
+    try {
+      await prisma.$transaction(async (tx) => {
+        await tx.financialMetricDefinition.update({
+          where: { id: originalDefinition.id },
+          data: {
+            displayName: "Configured revenue",
+            expectedPeriodKind: "INSTANT",
+            valueKind: "SHARE_COUNT",
+            canonicalUnit: "shares",
+            signConvention: "CUSTOM_SIGN",
+          },
+        });
+        await tx.financialMetricMapping.update({
+          where: { id: originalMapping.id },
+          data: {
+            metricDefinitionId: alternateDefinition.id,
+            dimensionsKey: '{"scope":"custom"}',
+            dimensionMappingJson: '{"providerAxis":"canonical"}',
+            providerPriority: 9,
+            mappingPriority: 42,
+            isActive: false,
+          },
+        });
+
+        await ensureSecMetricCatalog(tx);
+
+        const definition =
+          await tx.financialMetricDefinition.findUniqueOrThrow({
+            where: { key: "revenue" },
+          });
+        const mapping =
+          await tx.financialMetricMapping.findUniqueOrThrow({
+            where: mappingWhere,
+          });
+
+        expect(definition).toMatchObject({
+          displayName: "Configured revenue",
+          expectedPeriodKind: "INSTANT",
+          valueKind: "SHARE_COUNT",
+          canonicalUnit: "shares",
+          signConvention: "CUSTOM_SIGN",
+        });
+        expect(mapping).toMatchObject({
+          metricDefinitionId: alternateDefinition.id,
+          dimensionsKey: '{"scope":"custom"}',
+          dimensionMappingJson: '{"providerAxis":"canonical"}',
+          providerPriority: 9,
+          mappingPriority: 42,
+          isActive: false,
+        });
+      });
+    } finally {
+      await prisma.$transaction(async (tx) => {
+        await tx.financialMetricDefinition.update({
+          where: { id: originalDefinition.id },
+          data: {
+            displayName: originalDefinition.displayName,
+            expectedPeriodKind: originalDefinition.expectedPeriodKind,
+            valueKind: originalDefinition.valueKind,
+            canonicalUnit: originalDefinition.canonicalUnit,
+            signConvention: originalDefinition.signConvention,
+          },
+        });
+        await tx.financialMetricMapping.update({
+          where: { id: originalMapping.id },
+          data: {
+            metricDefinitionId: originalMapping.metricDefinitionId,
+            dimensionsKey: originalMapping.dimensionsKey,
+            dimensionMappingJson: originalMapping.dimensionMappingJson,
+            providerPriority: originalMapping.providerPriority,
+            mappingPriority: originalMapping.mappingPriority,
+            isActive: originalMapping.isActive,
+          },
+        });
+      });
+    }
+  });
+});
```


## Diff: M - apps/api/src/providers/financial/financial-catalog.ts

```diff
diff --git a/apps/api/src/providers/financial/financial-catalog.ts b/apps/api/src/providers/financial/financial-catalog.ts
index 26a9f7f1ff553d386918988162b3c8b7684ff4b9..b4ca8d4d223774a7c28c63dea48745430e18126d 100644
--- a/apps/api/src/providers/financial/financial-catalog.ts
+++ b/apps/api/src/providers/financial/financial-catalog.ts
@@ -107,13 +107,7 @@ export async function ensureSecMetricCatalog(
     await tx.financialMetricDefinition.upsert({
       where: { key: definition.key },
       create: definition,
-      update: {
-        displayName: definition.displayName,
-        expectedPeriodKind: definition.expectedPeriodKind,
-        valueKind: definition.valueKind,
-        canonicalUnit: definition.canonicalUnit,
-        signConvention: definition.signConvention,
-      },
+      update: {},
     });
   }
 
@@ -156,12 +150,7 @@ export async function ensureSecMetricCatalog(
         dimensionsKey,
         mappingPriority: mapping.mappingPriority ?? 0,
       },
-      update: {
-        metricDefinitionId,
-        dimensionsKey,
-        mappingPriority: mapping.mappingPriority ?? 0,
-        isActive: true,
-      },
+      update: {},
     });
   }
 }
```

## Commit `367b5c06478cf7ebf997d4df0ed81da696741c02`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `367b5c06478cf7ebf997d4df0ed81da696741c02`
- **Target commit:** `367b5c06478cf7ebf997d4df0ed81da696741c02`
- **Total chunks:** 6
- **Changed paths:** 7
- **Diff files exported:** 7
- **Paths excluded:** 0

## Commit information

- **Commit:** `367b5c06478cf7ebf997d4df0ed81da696741c02`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:11:13-05:00
  - **Message:** Reconcile financial selections authoritatively  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 1577
- Files covered: commit metadata only

### `SPDE-REVIEW-002.md`
- Characters: 7794
- Files covered:
  - `apps/api/src/providers/financial/financial-normalization-service.test.ts`

### `SPDE-REVIEW-003.md`
- Characters: 3038
- Files covered:
  - `apps/api/src/providers/financial/financial-normalization-service.test.ts`

### `SPDE-REVIEW-004.md`
- Characters: 7739
- Files covered:
  - `apps/api/src/providers/financial/financial-normalization-service.ts`

### `SPDE-REVIEW-005.md`
- Characters: 7239
- Files covered:
  - `apps/api/src/providers/financial/financial-normalization-service.ts`
  - `apps/api/src/providers/sec/sec-facts-service.test.ts`
  - `apps/api/src/providers/sec/sec-facts-service.ts`

### `SPDE-REVIEW-006.md`
- Characters: 5029
- Files covered:
  - `apps/api/src/providers/sec/sec-observation-persistence.test.ts`
  - `apps/api/src/providers/sec/sec-observation-persistence.ts`
  - `apps/api/src/routes/sec-import-routes.ts`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0001 of 0006

## Commit metadata and file summary

Selection: latest commit `367b5c06478cf7ebf997d4df0ed81da696741c02`

### Commit information

- **Commit:** `367b5c06478cf7ebf997d4df0ed81da696741c02`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:11:13-05:00
- **Message:**

  Reconcile financial selections authoritatively
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `M` - `apps/api/src/providers/financial/financial-normalization-service.test.ts`
- `M` - `apps/api/src/providers/financial/financial-normalization-service.ts`
- `M` - `apps/api/src/providers/sec/sec-facts-service.test.ts`
- `M` - `apps/api/src/providers/sec/sec-facts-service.ts`
- `M` - `apps/api/src/providers/sec/sec-observation-persistence.test.ts`
- `M` - `apps/api/src/providers/sec/sec-observation-persistence.ts`
- `M` - `apps/api/src/routes/sec-import-routes.ts`

### Change statistics
``text
 .../financial-normalization-service.test.ts        | 287 +++++++++++++++++++++
 .../financial/financial-normalization-service.ts   | 259 +++++++++++++++++++
 .../src/providers/sec/sec-facts-service.test.ts    |  20 ++
 apps/api/src/providers/sec/sec-facts-service.ts    |  16 +-
 .../sec/sec-observation-persistence.test.ts        |  11 +-
 .../providers/sec/sec-observation-persistence.ts   |   4 +
 apps/api/src/routes/sec-import-routes.ts           |  11 +-
 7 files changed, 603 insertions(+), 5 deletions(-)
``

### Excluded paths
None.

### Source chunk: `SPDE-REVIEW-002.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0002 of 0006

## Diff: M - apps/api/src/providers/financial/financial-normalization-service.test.ts - section 1 of 2

```diff
diff --git a/apps/api/src/providers/financial/financial-normalization-service.test.ts b/apps/api/src/providers/financial/financial-normalization-service.test.ts
index 52c0aed5751263c5ee6ea3edbb460bec4745dcfa..7a5b8c4458cee799f1448b522ece423f7c7683fc 100644
--- a/apps/api/src/providers/financial/financial-normalization-service.test.ts
+++ b/apps/api/src/providers/financial/financial-normalization-service.test.ts
@@ -76,6 +76,293 @@ async function createSourceVersion(
 }
 
 describe("normalizeIssuerFinancials", () => {
+  async function createIssuerAndInstrument() {
+    const suffix = randomUUID();
+    const issuer = await prisma.issuer.create({
+      data: {
+        legalName: `Financial Reconciliation Test ${suffix}`,
+        identifiers: {
+          create: {
+            provider: "SEC_EDGAR",
+            identifierType: "CIK",
+            identifierValue: `${Math.floor(Math.random() * 9_000_000_000 + 1_000_000_000)}`,
+          },
+        },
+      },
+      select: { id: true },
+    });
+    const instrument = await prisma.instrument.create({
+      data: {
+        symbol: `FR_${suffix}`,
+        name: "Financial Reconciliation Test Instrument",
+        instrumentType: "STOCK",
+        exchange: "NASDAQ",
+        currency: "USD",
+        issuerId: issuer.id,
+      },
+      select: { id: true },
+    });
+
+    return { issuer, instrument, suffix };
+  }
+
+  it("does not withdraw a selection for incomplete input but withdraws an invalid fact authoritatively", async () => {
+    const { issuer, instrument, suffix } =
+      await createIssuerAndInstrument();
+    const source = await createSourceFact(
+      instrument.id,
+      issuer.id,
+      {
+        accessionNumber: `${suffix}-q1`,
+        valueDecimal: "100",
+        periodStart: "2025-01-01",
+        periodEnd: "2025-03-31",
+        fiscalPeriod: "Q1",
+        filedAt: "2025-05-01",
+      },
+    );
+
+    await normalizeIssuerFinancials(issuer.id);
+    await createSourceVersion(source.observationId, {
+      accessionNumber: `${suffix}-q1`,
+      valueDecimal: "100",
+      periodStart: "2025-01-01",
+      periodEnd: "2025-01-10",
+      fiscalPeriod: "Q1",
+      filedAt: "2025-05-01",
+      versionNumber: 2,
+      fingerprint: `invalid-${suffix}`,
+      retrievedAt: "2025-05-03T01:00:00.000Z",
+    });
+
+    const incompleteRun = await normalizeIssuerFinancials(issuer.id);
+    const metricBeforeAuthoritativeRun =
+      await prisma.normalizedFinancialMetric.findFirstOrThrow({
+        where: {
+          period: {
+            issuerId: issuer.id,
+            periodKey:
+              "DURATION:QUARTERLY:FY2025:Q1:2025-01-01:2025-03-31",
+          },
+          definition: { key: "revenue" },
+          dimensionsKey: "{}",
+        },
+      });
+
+    expect(incompleteRun.reconciliationStatus).toBe("SKIPPED_INCOMPLETE");
+    expect(metricBeforeAuthoritativeRun.currentRevisionId).not.toBeNull();
+
+    const authoritativeRun = await normalizeIssuerFinancials(issuer.id, {
+      provider: "SEC_EDGAR",
+      completeness: "AUTHORITATIVE",
+      observationIds: [source.observationId],
+      coverageStartDate: "2025-01-01",
+    });
+    const invalidatedMetric =
+      await prisma.normalizedFinancialMetric.findUniqueOrThrow({
+        where: { id: metricBeforeAuthoritativeRun.id },
+        include: { revisions: { include: { sources: true } } },
+      });
+
+    expect(authoritativeRun.reconciliationStatus).toBe("AUTHORITATIVE");
+    expect(authoritativeRun.selectionsWithdrawn).toBe(1);
+    expect(invalidatedMetric.currentRevisionId).toBeNull();
+    expect(invalidatedMetric.selectionStatus).toBe("WITHDRAWN_INVALID");
+    expect(invalidatedMetric.selectionReason).toContain("UNSUPPORTED_DURATION");
+    expect(invalidatedMetric.revisions).toHaveLength(1);
+    expect(invalidatedMetric.revisions[0].sources).toHaveLength(1);
+  });
+
+  it("withdraws a prior period selection when a complete snapshot reclassifies its source fact", async () => {
+    const { issuer, instrument, suffix } =
+      await createIssuerAndInstrument();
+    const original = await createSourceFact(
+      instrument.id,
+      issuer.id,
+      {
+        accessionNumber: `${suffix}-filing`,
+        valueDecimal: "100",
+        periodStart: "2025-01-01",
+        periodEnd: "2025-03-31",
+        fiscalPeriod: "Q1",
+        filedAt: "2025-05-01",
+      },
+    );
+    await normalizeIssuerFinancials(issuer.id);
+
+    const reclassified = await createSourceFact(
+      instrument.id,
+      issuer.id,
+      {
+        accessionNumber: `${suffix}-filing`,
+        valueDecimal: "125",
+        periodStart: "2025-04-01",
+        periodEnd: "2025-06-30",
+        fiscalPeriod: "Q2",
+        filedAt: "2025-05-01",
+      },
+    );
+
+    const result = await normalizeIssuerFinancials(issuer.id, {
+      provider: "SEC_EDGAR",
+      completeness: "AUTHORITATIVE",
+      observationIds: [reclassified.observationId],
+      coverageStartDate: "2025-01-01",
+    });
+    const previousMetric =
+      await prisma.normalizedFinancialMetric.findFirstOrThrow({
+        where: {
+          period: {
+            issuerId: issuer.id,
+            periodKey:
+              "DURATION:QUARTERLY:FY2025:Q1:2025-01-01:2025-03-31",
+          },
+          definition: { key: "revenue" },
+          dimensionsKey: "{}",
+        },
+      });
+    const currentMetric =
+      await prisma.normalizedFinancialMetric.findFirstOrThrow({
+        where: {
+          period: {
+            issuerId: issuer.id,
+            periodKey:
+              "DURATION:QUARTERLY:FY2025:Q2:2025-04-01:2025-06-30",
+          },
+          definition: { key: "revenue" },
+          dimensionsKey: "{}",
+        },
+      });
+
+    expect(result.selectionsWithdrawn).toBe(1);
+    expect(previousMetric.currentRevisionId).toBeNull();
+    expect(previousMetric.selectionStatus).toBe("WITHDRAWN_RECLASSIFIED");
+    expect(currentMetric.currentRevisionId).not.toBeNull();
+    expect(original.observationId).not.toBe(reclassified.observationId);
+  });
+
+  it("withdraws the old dimension identity when an authoritative mapping changes", async () => {
+    const { issuer, instrument, suffix } =
+      await createIssuerAndInstrument();
+    const source = await createSourceFact(
+      instrument.id,
+      issuer.id,
+      {
+        accessionNumber: `${suffix}-q1`,
+        valueDecimal: "100",
+        periodStart: "2025-01-01",
+        periodEnd: "2025-03-31",
+        fiscalPeriod: "Q1",
+        filedAt: "2025-05-01",
+      },
+    );
+    await normalizeIssuerFinancials(issuer.id);
+
+    const mapping = await prisma.financialMetricMapping.findUniqueOrThrow({
+      where: {
+        provider_sourceNamespace_sourceMetric_sourceUnit: {
+          provider: "SEC_EDGAR",
+          sourceNamespace: "us-gaap",
+          sourceMetric:
+            "RevenueFromContractWithCustomerExcludingAssessedTax",
+          sourceUnit: "*",
+        },
+      },
+    });
+
+    try {
+      await prisma.financialMetricMapping.update({
+        where: { id: mapping.id },
+        data: { dimensionsKey: '{"scope":"segment","segment":"cloud"}' },
+      });
+
+      const result = await normalizeIssuerFinancials(issuer.id, {
+        provider: "SEC_EDGAR",
+        completeness: "AUTHORITATIVE",
+        observationIds: [source.observationId],
+        coverageStartDate: "2025-01-01",
+      });
+      const previousMetric =
+        await prisma.normalizedFinancialMetric.findFirstOrThrow({
+          where: {
```

### Source chunk: `SPDE-REVIEW-003.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0003 of 0006

## Diff: M - apps/api/src/providers/financial/financial-normalization-service.test.ts - section 2 of 2

```diff
+            period: {
+              issuerId: issuer.id,
+              periodKey:
+                "DURATION:QUARTERLY:FY2025:Q1:2025-01-01:2025-03-31",
+            },
+            definition: { key: "revenue" },
+            dimensionsKey: "{}",
+          },
+        });
+      const remappedMetric =
+        await prisma.normalizedFinancialMetric.findFirstOrThrow({
+          where: {
+            period: {
+              issuerId: issuer.id,
+              periodKey:
+                "DURATION:QUARTERLY:FY2025:Q1:2025-01-01:2025-03-31",
+            },
+            definition: { key: "revenue" },
+            dimensionsKey: '{"scope":"segment","segment":"cloud"}',
+          },
+        });
+
+      expect(result.selectionsWithdrawn).toBe(1);
+      expect(previousMetric.currentRevisionId).toBeNull();
+      expect(previousMetric.selectionStatus).toBe(
+        "WITHDRAWN_RECLASSIFIED",
+      );
+      expect(remappedMetric.currentRevisionId).not.toBeNull();
+    } finally {
+      await prisma.financialMetricMapping.update({
+        where: { id: mapping.id },
+        data: { dimensionsKey: mapping.dimensionsKey },
+      });
+    }
+  });
+
+  it("withdraws a metric absent from a complete snapshot but preserves its revision", async () => {
+    const { issuer, instrument, suffix } =
+      await createIssuerAndInstrument();
+    await createSourceFact(instrument.id, issuer.id, {
+      accessionNumber: `${suffix}-q1`,
+      valueDecimal: "100",
+      periodStart: "2025-01-01",
+      periodEnd: "2025-03-31",
+      fiscalPeriod: "Q1",
+      filedAt: "2025-05-01",
+    });
+    await normalizeIssuerFinancials(issuer.id);
+
+    const metric = await prisma.normalizedFinancialMetric.findFirstOrThrow({
+      where: {
+        period: {
+          issuerId: issuer.id,
+          periodKey:
+            "DURATION:QUARTERLY:FY2025:Q1:2025-01-01:2025-03-31",
+        },
+        definition: { key: "revenue" },
+        dimensionsKey: "{}",
+      },
+      include: { revisions: true },
+    });
+    const result = await normalizeIssuerFinancials(issuer.id, {
+      provider: "SEC_EDGAR",
+      completeness: "AUTHORITATIVE",
+      observationIds: [],
+      coverageStartDate: "2025-01-01",
+    });
+    const withdrawn = await prisma.normalizedFinancialMetric.findUniqueOrThrow({
+      where: { id: metric.id },
+      include: { revisions: true },
+    });
+
+    expect(result.selectionsWithdrawn).toBe(1);
+    expect(withdrawn.currentRevisionId).toBeNull();
+    expect(withdrawn.selectionStatus).toBe("WITHDRAWN_UNAVAILABLE");
+    expect(withdrawn.revisions).toHaveLength(1);
+  });
+
   it("persists derived revisions, complete provenance, and stable selections idempotently", async () => {
     const suffix = randomUUID();
     const issuer = await prisma.issuer.create({
```

### Source chunk: `SPDE-REVIEW-004.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0004 of 0006

## Diff: M - apps/api/src/providers/financial/financial-normalization-service.ts - section 1 of 2

```diff
diff --git a/apps/api/src/providers/financial/financial-normalization-service.ts b/apps/api/src/providers/financial/financial-normalization-service.ts
index 14ef0d7fd8a0f189b5ae1b7f6b65a486bb923b85..d6681b056aa43b42071ad754278e9ccdc71743f1 100644
--- a/apps/api/src/providers/financial/financial-normalization-service.ts
+++ b/apps/api/src/providers/financial/financial-normalization-service.ts
@@ -20,14 +20,30 @@ export interface NormalizeIssuerFinancialsResult {
   revisionsAlreadyExisted: number;
   selectionsChanged: number;
   selectionsUnchanged: number;
+  selectionsWithdrawn: number;
+  reconciliationStatus: "AUTHORITATIVE" | "SKIPPED_INCOMPLETE";
   issues: FinancialNormalizationIssue[];
 }
 
+export interface NormalizeIssuerFinancialsOptions {
+  provider: string;
+  completeness: "AUTHORITATIVE" | "INCOMPLETE";
+  observationIds: string[];
+  coverageStartDate: string;
+}
+
 function toDate(value: string | null): Date | null {
   if (!value) return null;
   return new Date(`${value}T00:00:00.000Z`);
 }
 
+function isValidDate(value: string): boolean {
+  if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return false;
+  const date = new Date(`${value}T00:00:00.000Z`);
+  return !Number.isNaN(date.getTime()) &&
+    date.toISOString().slice(0, 10) === value;
+}
+
 function identityKey(
   candidate: {
     issuerId: string;
@@ -44,6 +60,28 @@ function identityKey(
   ]);
 }
 
+function observationLineageKey(observation: {
+  source: string;
+  taxonomy: string;
+  tag: string;
+  unit: string;
+  accessionNumber: string | null;
+  filedAt: Date | null;
+  filingForm: string | null;
+}): string | null {
+  if (!observation.accessionNumber) return null;
+
+  return JSON.stringify([
+    observation.source,
+    observation.taxonomy,
+    observation.tag,
+    observation.unit,
+    observation.accessionNumber,
+    observation.filedAt?.toISOString() ?? null,
+    observation.filingForm,
+  ]);
+}
+
 function countUniqueMetrics(
   candidates: Parameters<typeof identityKey>[0][],
 ): number {
@@ -111,6 +149,7 @@ async function ensureIssuerExists(
 
 export async function normalizeIssuerFinancials(
   issuerId: string,
+  options?: NormalizeIssuerFinancialsOptions,
 ): Promise<NormalizeIssuerFinancialsResult> {
   const normalizedIssuerId = issuerId.trim();
 
@@ -118,6 +157,25 @@ export async function normalizeIssuerFinancials(
     throw new Error("Issuer ID is required.");
   }
 
+  const isAuthoritative = options?.completeness === "AUTHORITATIVE";
+  const snapshotProvider = options?.provider ?? "";
+  const coverageStartDate = isAuthoritative
+    ? toDate(options?.coverageStartDate ?? null)
+    : null;
+
+  if (
+    isAuthoritative &&
+    (!snapshotProvider ||
+      !coverageStartDate ||
+      !isValidDate(options?.coverageStartDate ?? ""))
+  ) {
+    throw new Error(
+      "Authoritative normalization requires a valid coverage start date.",
+    );
+  }
+
+  const snapshotObservationIds = new Set(options?.observationIds ?? []);
+
   return prisma.$transaction(async (tx) => {
     await ensureIssuerExists(tx, normalizedIssuerId);
     await ensureSecMetricCatalog(tx);
@@ -156,11 +214,50 @@ export async function normalizeIssuerFinancials(
       }),
     ]);
 
+    const previousSelections = isAuthoritative
+      ? await tx.normalizedFinancialMetric.findMany({
+        where: {
+          currentRevisionId: { not: null },
+          period: {
+            is: {
+              issuerId: normalizedIssuerId,
+              OR: [
+                { periodEnd: { gte: coverageStartDate! } },
+                { measurementDate: { gte: coverageStartDate! } },
+              ],
+            },
+          },
+        },
+        include: {
+          period: true,
+          definition: true,
+          currentRevision: {
+            include: {
+              sources: {
+                include: {
+                  observationVersion: {
+                    include: { observation: true },
+                  },
+                },
+              },
+            },
+          },
+        },
+      })
+      : [];
+
     const issues: FinancialNormalizationIssue[] = [];
     const facts = [];
 
     for (const version of versions) {
       const observation = version.observation;
+      if (
+        isAuthoritative &&
+        !snapshotObservationIds.has(observation.id)
+      ) {
+        continue;
+      }
+
       const mapping = mappingForObservation(
         {
           taxonomy: observation.taxonomy,
@@ -334,6 +431,10 @@ export async function normalizeIssuerFinancials(
 
     let selectionsChanged = 0;
     let selectionsUnchanged = 0;
+    let selectionsWithdrawn = 0;
+    const evaluatedIdentities = new Set(
+      normalized.selections.map((selection) => selection.metricIdentity),
+    );
 
     for (const selection of normalized.selections) {
       const candidate = selection.candidate;
@@ -463,6 +564,160 @@ export async function normalizeIssuerFinancials(
       }
     }
 
+    if (isAuthoritative) {
+      const currentLineages = new Map<string, Set<string>>();
+
+      for (const version of versions) {
+        const observation = version.observation;
+        if (!snapshotObservationIds.has(observation.id)) continue;
+
+        const lineageKey = observationLineageKey({
+          source: version.source,
+          taxonomy: observation.taxonomy,
+          tag: observation.tag,
+          unit: version.unit,
+          accessionNumber: version.accessionNumber,
+          filedAt: version.filedAt,
+          filingForm: version.filingForm,
+        });
+        if (!lineageKey) continue;
+
+        const observationIds = currentLineages.get(lineageKey) ??
+          new Set<string>();
+        observationIds.add(observation.id);
+        currentLineages.set(lineageKey, observationIds);
+      }
+
+      for (const previous of previousSelections) {
+        const metricIdentity = identityKey({
+          issuerId: normalizedIssuerId,
+          metricDefinitionId: previous.metricDefinitionId,
+          dimensionsKey: previous.dimensionsKey,
+          period: { periodKey: previous.period.periodKey },
+        });
+        if (evaluatedIdentities.has(metricIdentity)) continue;
+
+        const sources = previous.currentRevision?.sources ?? [];
+        const providerSources = sources.filter(
+          (source) =>
+            source.observationVersion.source === snapshotProvider,
+        );
+        if (
+          providerSources.length === 0 ||
+          providerSources.length !== sources.length
+        ) {
+          continue;
+        }
+
+        const sourceObservationIds = [
+          ...new Set(providerSources.map(
+            (source) => source.observationVersion.observationId,
+          )),
+        ];
+        const sourceObservationIdSet = new Set(sourceObservationIds);
+        const replacementCandidates = normalized.candidates.filter(
+          (candidate) =>
+            identityKey(candidate) !== metricIdentity &&
+            candidate.sources.some((source) =>
+              sourceObservationIds.includes(source.observationId)
+            ),
+        );
+        const issuesForSources = issues.filter((item) =>
+          item.sourceObservationIds.some((observationId) =>
+            sourceObservationIdSet.has(observationId)
+          )
+        );
+
+        let selectionStatus: string;
+        let selectionReason: string;
+
+        if (replacementCandidates.length > 0) {
+          selectionStatus = "WITHDRAWN_RECLASSIFIED";
+          selectionReason =
```

### Source chunk: `SPDE-REVIEW-005.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0005 of 0006

## Diff: M - apps/api/src/providers/financial/financial-normalization-service.ts - section 2 of 2

```diff
+            "Source facts now map to another normalized metric identity.";
+        } else if (issuesForSources.length > 0) {
+          const issue = issuesForSources[0];
+          if (issue.code.startsWith("UNMAPPED_")) {
+            selectionStatus = "WITHDRAWN_UNMAPPED";
+          } else if (
+            issue.code.startsWith("INVALID_") ||
+            issue.code.startsWith("INCOMPATIBLE_") ||
+            issue.code.startsWith("UNSUPPORTED_") ||
+            issue.code.startsWith("NON_ADDITIVE_")
+          ) {
+            selectionStatus = "WITHDRAWN_INVALID";
+          } else {
+            selectionStatus = "WITHDRAWN_UNAVAILABLE";
+          }
+          selectionReason = `${selectionStatus}: ${issue.code} - ${issue.details}`;
+        } else {
+          const relatedObservationIds = new Set<string>();
+          let hasUnmatchedSource = false;
+
+          for (const source of providerSources) {
+            const observationVersion = source.observationVersion;
+            const observation = observationVersion.observation;
+            if (snapshotObservationIds.has(observation.id)) continue;
+
+            const lineageKey = observationLineageKey({
+              source: observationVersion.source,
+              taxonomy: observation.taxonomy,
+              tag: observation.tag,
+              unit: observationVersion.unit,
+              accessionNumber: observationVersion.accessionNumber,
+              filedAt: observationVersion.filedAt,
+              filingForm: observationVersion.filingForm,
+            });
+            const related = lineageKey
+              ? currentLineages.get(lineageKey)
+              : undefined;
+
+            if (!related || related.size === 0) {
+              hasUnmatchedSource = true;
+              continue;
+            }
+
+            for (const observationId of related) {
+              relatedObservationIds.add(observationId);
+            }
+          }
+
+          if (relatedObservationIds.size === 1 && !hasUnmatchedSource) {
+            selectionStatus = "WITHDRAWN_RECLASSIFIED";
+            selectionReason =
+              "The authoritative source snapshot replaced a source fact with one reporting a different period or context.";
+          } else if (relatedObservationIds.size > 1) {
+            selectionStatus = "WITHDRAWN_AMBIGUOUS";
+            selectionReason =
+              "The authoritative source snapshot contains multiple possible replacements; manual review is required.";
+          } else {
+            selectionStatus = "WITHDRAWN_UNAVAILABLE";
+            selectionReason =
+              "The source fact was not present in the authoritative snapshot for this coverage period.";
+          }
+        }
+
+        await tx.normalizedFinancialMetric.update({
+          where: { id: previous.id },
+          data: {
+            currentRevisionId: null,
+            selectionStatus,
+            selectionPolicyVersion: SELECTION_POLICY_VERSION,
+            selectionReason,
+            selectionUpdatedAt: new Date(),
+          },
+        });
+        selectionsWithdrawn++;
+        issues.push({
+          code: selectionStatus,
+          metricKey: previous.definition.key,
+          periodKey: previous.period.periodKey,
+          sourceObservationIds,
+          details: selectionReason,
+        });
+      }
+    }
+
     return {
       issuerId: normalizedIssuerId,
       sourceVersionsRead: versions.length,
@@ -491,6 +746,10 @@ export async function normalizeIssuerFinancials(
       revisionsAlreadyExisted,
       selectionsChanged,
       selectionsUnchanged,
+      selectionsWithdrawn,
+      reconciliationStatus: isAuthoritative
+        ? "AUTHORITATIVE"
+        : "SKIPPED_INCOMPLETE",
       issues,
     };
   });
```


## Diff: M - apps/api/src/providers/sec/sec-facts-service.test.ts

```diff
diff --git a/apps/api/src/providers/sec/sec-facts-service.test.ts b/apps/api/src/providers/sec/sec-facts-service.test.ts
index 7512c77aa49b430a6ee34e969e5ced6edf7eeb3f..ccb19364c4418a792d837f4f40ddf437406d5611 100644
--- a/apps/api/src/providers/sec/sec-facts-service.test.ts
+++ b/apps/api/src/providers/sec/sec-facts-service.test.ts
@@ -81,6 +81,8 @@ describe("SecFactsService", () => {
 
     expect(result.entityName).toBe("Apple Inc.");
     expect(result.source).toBe("SEC_EDGAR");
+    expect(result.isComplete).toBe(true);
+    expect(result.coverageStartDate).toMatch(/^\d{4}-\d{2}-\d{2}$/);
 
     expect(result.observations).toHaveLength(3);
 
@@ -180,4 +182,22 @@ describe("SecFactsService", () => {
     expect(result.unavailableMetrics).toContain("ebitda");
     expect(result.unavailableMetrics).toContain("freeCashFlow");
   });
+
+  it("marks a malformed facts payload incomplete", async () => {
+    const client: SecJsonClient = {
+      async getJson<T>() {
+        return {
+          cik: 320193,
+          entityName: "Apple Inc.",
+        } as T;
+      },
+    };
+
+    const result = await new SecFactsService(client).getFinancialData(
+      "0000320193",
+    );
+
+    expect(result.isComplete).toBe(false);
+    expect(result.observations).toHaveLength(0);
+  });
 });
```


## Diff: M - apps/api/src/providers/sec/sec-facts-service.ts

```diff
diff --git a/apps/api/src/providers/sec/sec-facts-service.ts b/apps/api/src/providers/sec/sec-facts-service.ts
index 56dcede20ca785cd4cf2418966ac14ff3e5a9e97..4180d82cc65003b9314222495d986ff395788c1d 100644
--- a/apps/api/src/providers/sec/sec-facts-service.ts
+++ b/apps/api/src/providers/sec/sec-facts-service.ts
@@ -31,6 +31,8 @@ export interface SecFinancialDataResult {
   source: "SEC_EDGAR";
   retrievedAt: string;
   historyYears: number;
+  coverageStartDate: string;
+  isComplete: boolean;
   observations: SecFactObservation[];
   unavailableMetrics: string[];
   limitations: string[];
@@ -55,10 +57,10 @@ interface SecXbrlConcept {
 interface SecCompanyFacts {
   cik: number;
   entityName: string;
-  facts: Record<
+  facts?: Record<
     string,
     Record<string, SecXbrlConcept>
-  >;
+  > | null;
 }
 
 interface MetricDefinition {
@@ -260,10 +262,16 @@ export class SecFactsService {
       await this.client.getJson<SecCompanyFacts>(url);
 
     const cutoffDate = getCutoffDate(historyYears);
+    const rawFacts: unknown = data?.facts;
+    const isComplete = rawFacts !== null &&
+      typeof rawFacts === "object" &&
+      !Array.isArray(rawFacts);
     const observations: SecFactObservation[] = [];
     const unavailableMetrics: string[] = [];
 
-    const taxonomies = data.facts ?? {};
+    const taxonomies = isComplete
+      ? rawFacts as NonNullable<SecCompanyFacts["facts"]>
+      : {};
 
     for (const definition of METRIC_DEFINITIONS) {
       const candidates: Array<{
@@ -393,6 +401,8 @@ export class SecFactsService {
       source: "SEC_EDGAR",
       retrievedAt: new Date().toISOString(),
       historyYears,
+      coverageStartDate: cutoffDate,
+      isComplete,
       observations,
       unavailableMetrics,
       limitations: [
```

### Source chunk: `SPDE-REVIEW-006.md`

# SPDE Git Review

Commit: `367b5c06478cf7ebf997d4df0ed81da696741c02`
Chunk: 0006 of 0006

## Diff: M - apps/api/src/providers/sec/sec-observation-persistence.test.ts

```diff
diff --git a/apps/api/src/providers/sec/sec-observation-persistence.test.ts b/apps/api/src/providers/sec/sec-observation-persistence.test.ts
index 046492a7ea6b34452ad93ac0acac2aa52a848bc0..e5fcc4b798f03fec005727289ed3acc979807cdf 100644
--- a/apps/api/src/providers/sec/sec-observation-persistence.test.ts
+++ b/apps/api/src/providers/sec/sec-observation-persistence.test.ts
@@ -61,12 +61,17 @@ function makeObservation(
 function makeResult(
   observations: SecFactObservation[],
 ): SecFinancialDataResult {
+  const coverageStart = new Date();
+  coverageStart.setUTCFullYear(coverageStart.getUTCFullYear() - 5);
+
   return {
     cik: randomCik(),
     entityName: "Test Corporation",
     source: "SEC_EDGAR",
     retrievedAt: new Date().toISOString(),
     historyYears: 5,
+    coverageStartDate: coverageStart.toISOString().slice(0, 10),
+    isComplete: true,
     observations,
     unavailableMetrics: [],
     limitations: [],
@@ -94,6 +99,7 @@ describe("SEC observation persistence", () => {
     expect(result.alreadyExisted).toBe(0);
     expect(result.versionsInserted).toBe(1);
     expect(result.versionsAlreadyExisted).toBe(0);
+    expect(result.observationIds).toHaveLength(1);
 
     const count = await prisma.financialObservation.count({
       where: { instrumentId },
@@ -114,7 +120,7 @@ describe("SEC observation persistence", () => {
     const instrumentId = await createTestInstrument();
     const data = makeResult([makeObservation()]);
 
-    await persist(instrumentId, data);
+    const firstImport = await persist(instrumentId, data);
 
     const secondImport = await persist(instrumentId, data);
 
@@ -122,6 +128,9 @@ describe("SEC observation persistence", () => {
     expect(secondImport.alreadyExisted).toBe(1);
     expect(secondImport.versionsInserted).toBe(0);
     expect(secondImport.versionsAlreadyExisted).toBe(1);
+    expect(secondImport.observationIds).toEqual(
+      firstImport.observationIds,
+    );
 
     const count = await prisma.financialObservation.count({
       where: { instrumentId },
```


## Diff: M - apps/api/src/providers/sec/sec-observation-persistence.ts

```diff
diff --git a/apps/api/src/providers/sec/sec-observation-persistence.ts b/apps/api/src/providers/sec/sec-observation-persistence.ts
index b7cb79dbc8f66fcd6ed0c12a062f8d3debffc925..05ae4a9ba0e868da64d711fff2f3ef75d155ae26 100644
--- a/apps/api/src/providers/sec/sec-observation-persistence.ts
+++ b/apps/api/src/providers/sec/sec-observation-persistence.ts
@@ -19,6 +19,7 @@ export interface PersistSecObservationsResult {
   alreadyExisted: number;
   versionsInserted: number;
   versionsAlreadyExisted: number;
+  observationIds: string[];
 }
 
 function toDate(value: string | null): Date | null {
@@ -230,6 +231,7 @@ export async function persistSecObservations(
   let versionsInserted = 0;
   let versionsAlreadyExisted = 0;
   let issuerId = "";
+  const observationIds = new Set<string>();
 
   await prisma.$transaction(async (tx) => {
     issuerId = await resolveIssuer(
@@ -272,6 +274,7 @@ export async function persistSecObservations(
         observationId = created.id;
         inserted++;
       }
+      observationIds.add(observationId);
 
       const contentFingerprint = fingerprintVersion(data.version);
       const existingVersion =
@@ -317,5 +320,6 @@ export async function persistSecObservations(
     alreadyExisted,
     versionsInserted,
     versionsAlreadyExisted,
+    observationIds: [...observationIds],
   };
 }
```


## Diff: M - apps/api/src/routes/sec-import-routes.ts

```diff
diff --git a/apps/api/src/routes/sec-import-routes.ts b/apps/api/src/routes/sec-import-routes.ts
index 5909ab684326fe3f51874c609f4969180ce6d18e..c32780ff4662a0a1f8b1f88809ff4317ba055e05 100644
--- a/apps/api/src/routes/sec-import-routes.ts
+++ b/apps/api/src/routes/sec-import-routes.ts
@@ -129,8 +129,17 @@ export async function secImportRoutes(app: FastifyInstance) {
           instrument.id,
           financialData
         );
+        const { observationIds, ...persistenceSummary } = persistence;
         const normalization = await normalizeIssuerFinancials(
           persistence.issuerId,
+          {
+            provider: "SEC_EDGAR",
+            completeness: financialData.isComplete
+              ? "AUTHORITATIVE"
+              : "INCOMPLETE",
+            observationIds,
+            coverageStartDate: financialData.coverageStartDate,
+          },
         );
 
         return reply.code(200).send({
@@ -148,7 +157,7 @@ export async function secImportRoutes(app: FastifyInstance) {
             name: company.name,
           },
           historyYears,
-          persistence,
+          persistence: persistenceSummary,
           normalization,
           unavailableMetrics: financialData.unavailableMetrics,
           limitations: financialData.limitations,
```

## Commit `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
- **Target commit:** `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
- **Total chunks:** 2
- **Changed paths:** 4
- **Diff files exported:** 4
- **Paths excluded:** 0

## Commit information

- **Commit:** `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:11:20-05:00
  - **Message:** Isolate API tests in temporary databases  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 6895
- Files covered:
  - `apps/api/scripts/run-tests.ts`
  - `apps/api/src/test/setup.ts`
  - `apps/api/src/test/test-database-guard.test.ts`

### `SPDE-REVIEW-002.md`
- Characters: 2120
- Files covered:
  - `apps/api/src/test/test-database-guard.ts`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
Chunk: 0001 of 0002

## Commit metadata and file summary

Selection: latest commit `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`

### Commit information

- **Commit:** `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:11:20-05:00
- **Message:**

  Isolate API tests in temporary databases
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `M` - `apps/api/scripts/run-tests.ts`
- `M` - `apps/api/src/test/setup.ts`
- `A` - `apps/api/src/test/test-database-guard.test.ts`
- `A` - `apps/api/src/test/test-database-guard.ts`

### Change statistics
``text
 apps/api/scripts/run-tests.ts                 | 94 +++++++++++++++++++--------
 apps/api/src/test/setup.ts                    | 19 ++----
 apps/api/src/test/test-database-guard.test.ts | 41 ++++++++++++
 apps/api/src/test/test-database-guard.ts      | 51 +++++++++++++++
 4 files changed, 164 insertions(+), 41 deletions(-)
 create mode 100644 apps/api/src/test/test-database-guard.test.ts
 create mode 100644 apps/api/src/test/test-database-guard.ts
``

### Excluded paths
None.

## Diff: M - apps/api/scripts/run-tests.ts

```diff
diff --git a/apps/api/scripts/run-tests.ts b/apps/api/scripts/run-tests.ts
index 24d573fe42ca6465b3ca5c87f2aec13d145b3dee..ade3e9a592959f34933187ac6bf7cb059e3da22c 100644
--- a/apps/api/scripts/run-tests.ts
+++ b/apps/api/scripts/run-tests.ts
@@ -1,5 +1,6 @@
-
 import { spawnSync } from "node:child_process";
+import { mkdtempSync, rmSync } from "node:fs";
+import os from "node:os";
 import path from "node:path";
 import { fileURLToPath } from "node:url";
 
@@ -7,38 +8,75 @@ const apiRoot = path.resolve(
   path.dirname(fileURLToPath(import.meta.url)),
   "..",
 );
+const temporaryRoot = path.resolve(os.tmpdir());
+const temporaryDatabaseDirectory = mkdtempSync(
+  path.join(temporaryRoot, "spde-api-test-"),
+);
+const temporaryDatabasePath = path.join(
+  temporaryDatabaseDirectory,
+  "spde-api-test.sqlite",
+);
+const databaseUrl =
+  `file:${temporaryDatabasePath.replace(/\\/g, "/")}`;
+const testEnvironment = {
+  ...process.env,
+  DATABASE_URL: databaseUrl,
+  SPDE_TEST_DATABASE_DIR: temporaryDatabaseDirectory,
+  SPDE_TEST_RUNNER: "1",
+};
 
-const databaseUrl = process.env.DATABASE_URL?.trim();
+function runPnpm(args: string[]): number {
+  const result = spawnSync("pnpm", args, {
+    cwd: apiRoot,
+    stdio: "inherit",
+    shell: process.platform === "win32",
+    env: testEnvironment,
+  });
 
-if (!databaseUrl) {
-  throw new Error(
-    "Set DATABASE_URL to a disposable SQLite database before running API tests.",
-  );
+  if (result.error) throw result.error;
+  return result.status ?? 1;
 }
 
-if (/(?:^|[\\/])(?:dev|test)\.db(?:[?#].*)?$/i.test(databaseUrl)) {
-  throw new Error(
-    "API tests cannot use dev.db or the existing test.db.",
-  );
+function removeTemporaryDatabaseDirectory(): void {
+  const resolvedDirectory = path.resolve(temporaryDatabaseDirectory);
+  if (
+    path.dirname(resolvedDirectory) !== temporaryRoot ||
+    !path.basename(resolvedDirectory).startsWith("spde-api-test-")
+  ) {
+    throw new Error(
+      "Refusing to remove a directory not created for this test run.",
+    );
+  }
+
+  rmSync(resolvedDirectory, { recursive: true, force: true });
 }
 
-const result = spawnSync(
-  "pnpm",
-  [
-    "exec",
-    "vitest",
-    "run",
-    "--no-file-parallelism",
-    "--maxWorkers=1",
-  ],
-  {
-    cwd: apiRoot,
-    stdio: "inherit",
-    shell: process.platform === "win32",
-    env: process.env,
-  },
-);
+let exitCode = 1;
 
-if (result.error) throw result.error;
+try {
+  console.log(`Disposable API test database: ${temporaryDatabasePath}`);
+
+  const migrationStatus = runPnpm([
+    "exec",
+    "prisma",
+    "migrate",
+    "deploy",
+  ]);
+  if (migrationStatus !== 0) {
+    exitCode = migrationStatus;
+  } else {
+    exitCode = runPnpm([
+      "exec",
+      "vitest",
+      "run",
+      "--no-file-parallelism",
+      "--maxWorkers=1",
+    ]);
+  }
+} catch (error) {
+  console.error(error instanceof Error ? error.message : error);
+} finally {
+  removeTemporaryDatabaseDirectory();
+}
 
-process.exitCode = result.status ?? 1;
+process.exitCode = exitCode;
```


## Diff: M - apps/api/src/test/setup.ts

```diff
diff --git a/apps/api/src/test/setup.ts b/apps/api/src/test/setup.ts
index f789de33db50202a7020a883e2286b4d6e0848af..9785d0fcddbf8c918da0444c3754a60c8f62cc3a 100644
--- a/apps/api/src/test/setup.ts
+++ b/apps/api/src/test/setup.ts
@@ -1,15 +1,8 @@
 import "dotenv/config";
+import { assertDisposableTestDatabase } from "./test-database-guard.js";
 
-const databaseUrl = process.env.DATABASE_URL?.trim();
-
-if (!databaseUrl) {
-  throw new Error(
-    "Set DATABASE_URL to a disposable SQLite database before running API tests.",
-  );
-}
-
-if (/(?:^|[\\/])(?:dev|test)\.db(?:[?#].*)?$/i.test(databaseUrl)) {
-  throw new Error(
-    "API tests cannot use dev.db or the existing test.db.",
-  );
-}
+assertDisposableTestDatabase({
+  databaseUrl: process.env.DATABASE_URL,
+  temporaryDirectory: process.env.SPDE_TEST_DATABASE_DIR,
+  runnerMarker: process.env.SPDE_TEST_RUNNER,
+});
```


## Diff: A - apps/api/src/test/test-database-guard.test.ts

```diff
diff --git a/apps/api/src/test/test-database-guard.test.ts b/apps/api/src/test/test-database-guard.test.ts
new file mode 100644
index 0000000000000000000000000000000000000000..0979e847ba20744df8dfa07dd378638482258997
--- /dev/null
+++ b/apps/api/src/test/test-database-guard.test.ts
@@ -0,0 +1,41 @@
+import os from "node:os";
+import path from "node:path";
+import { describe, expect, it } from "vitest";
+import { assertDisposableTestDatabase } from "./test-database-guard.js";
+
+describe("assertDisposableTestDatabase", () => {
+  const temporaryDirectory = path.join(
+    os.tmpdir(),
+    "spde-api-test-example",
+  );
+  const databasePath = path.join(
+    temporaryDirectory,
+    "spde-api-test.sqlite",
+  ).replace(/\\/g, "/");
+
+  it("accepts only the runner-owned SQLite database path", () => {
+    expect(() => assertDisposableTestDatabase({
+      databaseUrl: `file:${databasePath}`,
+      temporaryDirectory,
+      runnerMarker: "1",
+    })).not.toThrow();
+  });
+
+  it("rejects known repository databases and unowned database paths", () => {
+    expect(() => assertDisposableTestDatabase({
+      databaseUrl: "file:./dev.db",
+      temporaryDirectory,
+      runnerMarker: "1",
+    })).toThrow();
+
+    expect(() => assertDisposableTestDatabase({
+      databaseUrl: "file:./some-other.sqlite",
+      temporaryDirectory,
+      runnerMarker: "1",
+    })).toThrow();
+
+    expect(() => assertDisposableTestDatabase({
+      databaseUrl: "file:./prisma/test.db",
+    })).toThrow();
+  });
+});
```

### Source chunk: `SPDE-REVIEW-002.md`

# SPDE Git Review

Commit: `bee42f6305b0fb5ebbaf07c556767eefa66cecdc`
Chunk: 0002 of 0002

## Diff: A - apps/api/src/test/test-database-guard.ts

```diff
diff --git a/apps/api/src/test/test-database-guard.ts b/apps/api/src/test/test-database-guard.ts
new file mode 100644
index 0000000000000000000000000000000000000000..b40f43af6b010a1c505d1b31a0e1d1e6cf28b7c7
--- /dev/null
+++ b/apps/api/src/test/test-database-guard.ts
@@ -0,0 +1,51 @@
+import os from "node:os";
+import path from "node:path";
+
+export interface TestDatabaseEnvironment {
+  databaseUrl?: string;
+  temporaryDirectory?: string;
+  runnerMarker?: string;
+}
+
+export function assertDisposableTestDatabase(
+  environment: TestDatabaseEnvironment,
+): void {
+  const databaseUrl = environment.databaseUrl?.trim();
+  const temporaryDirectory = environment.temporaryDirectory?.trim();
+
+  if (!databaseUrl || !temporaryDirectory) {
+    throw new Error(
+      "Run API tests through the disposable database test runner.",
+    );
+  }
+
+  if (environment.runnerMarker !== "1") {
+    throw new Error(
+      "API tests require the disposable database test runner.",
+    );
+  }
+
+  const resolvedTemporaryRoot = path.resolve(os.tmpdir());
+  const resolvedTemporaryDirectory = path.resolve(temporaryDirectory);
+  const expectedDatabasePath = path.resolve(
+    resolvedTemporaryDirectory,
+    "spde-api-test.sqlite",
+  );
+  const configuredDatabasePath = databaseUrl.startsWith("file:")
+    ? path.resolve(databaseUrl.slice("file:".length))
+    : "";
+  const normalizeForComparison = (value: string) =>
+    process.platform === "win32" ? value.toLowerCase() : value;
+
+  if (
+    normalizeForComparison(path.dirname(resolvedTemporaryDirectory)) !==
+      normalizeForComparison(resolvedTemporaryRoot) ||
+    !path.basename(resolvedTemporaryDirectory).startsWith("spde-api-test-") ||
+    normalizeForComparison(configuredDatabasePath) !==
+      normalizeForComparison(expectedDatabasePath)
+  ) {
+    throw new Error(
+      "API tests must use the SQLite database created in this run's temporary directory.",
+    );
+  }
+}
```

## Commit `a52598c088d9b882d6331e3fad19c23604212594`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `a52598c088d9b882d6331e3fad19c23604212594`
- **Target commit:** `a52598c088d9b882d6331e3fad19c23604212594`
- **Total chunks:** 1
- **Changed paths:** 1
- **Diff files exported:** 1
- **Paths excluded:** 0

## Commit information

- **Commit:** `a52598c088d9b882d6331e3fad19c23604212594`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:11:26-05:00
  - **Message:** Test shared issuer financial history  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 6016
- Files covered:
  - `apps/api/src/providers/financial/financial-issuer-sharing.test.ts`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `a52598c088d9b882d6331e3fad19c23604212594`
Chunk: 0001 of 0001

## Commit metadata and file summary

Selection: latest commit `a52598c088d9b882d6331e3fad19c23604212594`

### Commit information

- **Commit:** `a52598c088d9b882d6331e3fad19c23604212594`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:11:26-05:00
- **Message:**

  Test shared issuer financial history
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `A` - `apps/api/src/providers/financial/financial-issuer-sharing.test.ts`

### Change statistics
``text
 .../financial/financial-issuer-sharing.test.ts     | 130 +++++++++++++++++++++
 1 file changed, 130 insertions(+)
 create mode 100644 apps/api/src/providers/financial/financial-issuer-sharing.test.ts
``

### Excluded paths
None.

## Diff: A - apps/api/src/providers/financial/financial-issuer-sharing.test.ts

```diff
diff --git a/apps/api/src/providers/financial/financial-issuer-sharing.test.ts b/apps/api/src/providers/financial/financial-issuer-sharing.test.ts
new file mode 100644
index 0000000000000000000000000000000000000000..0d60577d11dd9f551d848db45ceebfa73d7ca687
--- /dev/null
+++ b/apps/api/src/providers/financial/financial-issuer-sharing.test.ts
@@ -0,0 +1,130 @@
+import { randomUUID } from "node:crypto";
+import { describe, expect, it } from "vitest";
+import { prisma } from "../../lib/prisma.js";
+import type { SecFinancialDataResult } from "../sec/sec-facts-service.js";
+import { persistSecObservations } from "../sec/sec-observation-persistence.js";
+import { normalizeIssuerFinancials } from "./financial-normalization-service.js";
+
+describe("issuer-level financial history", () => {
+  it("shares normalized history across issuer instruments without duplicating observations", async () => {
+    const suffix = randomUUID();
+    const cik = Math.floor(
+      Math.random() * 9_000_000_000 + 1_000_000_000,
+    ).toString();
+    const issuer = await prisma.issuer.create({
+      data: {
+        legalName: `Shared Issuer Test ${suffix}`,
+        identifiers: {
+          create: {
+            provider: "SEC_EDGAR",
+            identifierType: "CIK",
+            identifierValue: cik,
+          },
+        },
+      },
+      select: { id: true },
+    });
+    const firstInstrument = await prisma.instrument.create({
+      data: {
+        symbol: `SH1_${suffix}`,
+        name: "First Shared Issuer Test Instrument",
+        instrumentType: "STOCK",
+        exchange: "NASDAQ",
+        currency: "USD",
+        issuerId: issuer.id,
+      },
+      select: { id: true },
+    });
+    const secondInstrument = await prisma.instrument.create({
+      data: {
+        symbol: `SH2_${suffix}`,
+        name: "Second Shared Issuer Test Instrument",
+        instrumentType: "STOCK",
+        exchange: "NYSE",
+        currency: "USD",
+        issuerId: issuer.id,
+      },
+      select: { id: true },
+    });
+    const financialData: SecFinancialDataResult = {
+      cik,
+      entityName: "Shared Issuer Test",
+      source: "SEC_EDGAR",
+      retrievedAt: "2025-05-02T00:00:00.000Z",
+      historyYears: 5,
+      coverageStartDate: "2025-01-01",
+      isComplete: true,
+      observations: [{
+        metric: "revenue",
+        taxonomy: "us-gaap",
+        tag: "RevenueFromContractWithCustomerExcludingAssessedTax",
+        value: 100,
+        valueDecimal: "100",
+        unit: "USD",
+        sourceDimensionsJson: null,
+        start: "2025-01-01",
+        end: "2025-03-31",
+        fiscalYear: 2025,
+        fiscalPeriod: "Q1",
+        form: "10-Q",
+        filed: "2025-05-01",
+        accessionNumber: `${suffix}-shared-filing`,
+      }],
+      unavailableMetrics: [],
+      limitations: [],
+    };
+
+    const firstImport = await persistSecObservations(
+      firstInstrument.id,
+      financialData,
+    );
+    const secondImport = await persistSecObservations(
+      secondInstrument.id,
+      financialData,
+    );
+    const normalization = await normalizeIssuerFinancials(issuer.id, {
+      provider: "SEC_EDGAR",
+      completeness: "AUTHORITATIVE",
+      observationIds: secondImport.observationIds,
+      coverageStartDate: financialData.coverageStartDate,
+    });
+
+    const observations = await prisma.financialObservation.findMany({
+      where: { issuerId: issuer.id },
+      include: { versions: true },
+    });
+    const firstIssuerId = (await prisma.instrument.findUniqueOrThrow({
+      where: { id: firstInstrument.id },
+      select: { issuerId: true },
+    })).issuerId;
+    const secondIssuerId = (await prisma.instrument.findUniqueOrThrow({
+      where: { id: secondInstrument.id },
+      select: { issuerId: true },
+    })).issuerId;
+    if (firstIssuerId === null || secondIssuerId === null) {
+      throw new Error("Both test instruments must retain their issuer link.");
+    }
+
+    const firstHistory = await prisma.normalizedFinancialMetric.findMany({
+      where: { period: { issuerId: firstIssuerId } },
+      include: { currentRevision: true, period: true },
+    });
+    const secondHistory = await prisma.normalizedFinancialMetric.findMany({
+      where: { period: { issuerId: secondIssuerId } },
+      include: { currentRevision: true, period: true },
+    });
+
+    expect(firstImport.inserted).toBe(1);
+    expect(secondImport.inserted).toBe(0);
+    expect(secondImport.alreadyExisted).toBe(1);
+    expect(secondImport.observationIds).toEqual(firstImport.observationIds);
+    expect(observations).toHaveLength(1);
+    expect(observations[0].instrumentId).toBe(firstInstrument.id);
+    expect(observations[0].versions).toHaveLength(1);
+    expect(firstIssuerId).toBe(issuer.id);
+    expect(secondIssuerId).toBe(issuer.id);
+    expect(normalization.reportedQuarterlyMetrics).toBe(1);
+    expect(firstHistory).toEqual(secondHistory);
+    expect(firstHistory[0].currentRevision?.valueDecimal).toBe("100");
+  });
+});
```

## Commit `1cba430d5debb5afc1f0ff30220c247a1531b411`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `1cba430d5debb5afc1f0ff30220c247a1531b411`
- **Target commit:** `1cba430d5debb5afc1f0ff30220c247a1531b411`
- **Total chunks:** 1
- **Changed paths:** 2
- **Diff files exported:** 2
- **Paths excluded:** 0

## Commit information

- **Commit:** `1cba430d5debb5afc1f0ff30220c247a1531b411`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:14:59-05:00
  - **Message:** Route workspace tests through isolated runners  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 1902
- Files covered:
  - `apps/web/package.json`
  - `package.json`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `1cba430d5debb5afc1f0ff30220c247a1531b411`
Chunk: 0001 of 0001

## Commit metadata and file summary

Selection: latest commit `1cba430d5debb5afc1f0ff30220c247a1531b411`

### Commit information

- **Commit:** `1cba430d5debb5afc1f0ff30220c247a1531b411`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:14:59-05:00
- **Message:**

  Route workspace tests through isolated runners
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `M` - `apps/web/package.json`
- `M` - `package.json`

### Change statistics
``text
 apps/web/package.json | 2 +-
 package.json          | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
``

### Excluded paths
None.

## Diff: M - apps/web/package.json

```diff
diff --git a/apps/web/package.json b/apps/web/package.json
index e55934961c1bf7fdfffe44d04cd0977e13f6ed3c..dc4ba4f846ec46a3749c0263f89e7c1a2b73e97a 100644
--- a/apps/web/package.json
+++ b/apps/web/package.json
@@ -6,7 +6,7 @@
   "scripts": {
     "dev": "vite",
     "build": "tsc -b && vite build",
-    "test": "../api/node_modules/.bin/vitest run --no-file-parallelism --maxWorkers=1",
+    "test": "node ../api/node_modules/vitest/vitest.mjs run --no-file-parallelism --maxWorkers=1",
     "lint": "oxlint",
     "preview": "vite preview"
   },
```


## Diff: M - package.json

```diff
diff --git a/package.json b/package.json
index 6012293251c33d68e27471c5bc6fc0f3fa19e23c..ccb3f923d3b0e6a5f5ee1132271ab00ce8b370f8 100644
--- a/package.json
+++ b/package.json
@@ -5,7 +5,7 @@
   "scripts": {
     "dev": "pnpm --parallel --filter @spde/api --filter @spde/web dev",
     "build": "pnpm -r build",
-    "test": "vitest run --no-file-parallelism --maxWorkers=1 --minWorkers=1",
+    "test": "pnpm --filter @spde/api test && pnpm --filter web test",
     "typecheck": "pnpm -r typecheck"
   }
 }
```

## Commit `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`

### Coverage manifest

# SPDE Git Review Manifest

- **Selection:** `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
- **Target commit:** `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
- **Total chunks:** 2
- **Changed paths:** 1
- **Diff files exported:** 1
- **Paths excluded:** 0

## Commit information

- **Commit:** `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
  - **Author:** Dominik Czuban <dczuban@realtor.ca>
  - **Date:** 2026-12-03T22:15:11-05:00
  - **Message:** Update SPDE stabilization status  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

## Chunk contents

### `SPDE-REVIEW-001.md`
- Characters: 8189
- Files covered:
  - `docs/SPDE-PROJECT-STATUS.md`

### `SPDE-REVIEW-002.md`
- Characters: 8687
- Files covered:
  - `docs/SPDE-PROJECT-STATUS.md`

## Excluded paths
None.

## Coverage validation
- Every changed path was either exported in full or listed above as excluded.
- Exported diff sections were reassembled and compared with their complete Git diff.
- Every chunk was checked against the 9500-character maximum.
- No diff content was silently omitted.

### Source chunk: `SPDE-REVIEW-001.md`

# SPDE Git Review

Commit: `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
Chunk: 0001 of 0002

## Commit metadata and file summary

Selection: latest commit `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`

### Commit information

- **Commit:** `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
- **Author:** Dominik Czuban <dczuban@realtor.ca>
- **Date:** 2026-12-03T22:15:11-05:00
- **Message:**

  Update SPDE stabilization status
  
  Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Changed-file summary
- `M` - `docs/SPDE-PROJECT-STATUS.md`

### Change statistics
``text
 docs/SPDE-PROJECT-STATUS.md | 43 +++++++++++++++++++++++++++++--------------
 1 file changed, 29 insertions(+), 14 deletions(-)
``

### Excluded paths
None.

## Diff: M - docs/SPDE-PROJECT-STATUS.md - section 1 of 3

```diff
diff --git a/docs/SPDE-PROJECT-STATUS.md b/docs/SPDE-PROJECT-STATUS.md
index 6447ac1be4e594caaff0862c71b13cbe68e7d27d..d1c3801019c3e21deb0b5fa715d1c5a2e309839e 100644
--- a/docs/SPDE-PROJECT-STATUS.md
+++ b/docs/SPDE-PROJECT-STATUS.md
@@ -1,7 +1,7 @@
 # SPDE — Project Status and Master Reference
 
 **Project:** Strategic Portfolio Decision Engine (SPDE)  
-**Status date:** November 30, 2026  
+**Status date:** December 3, 2026
 **Project type:** Standalone investment analysis and portfolio decision-support application
 
 ---
@@ -633,7 +633,7 @@ Prisma configuration is apps/api/prisma.config.ts. apps/api/.env defaults DATABA
 | Path | Intended use |
 |---|---|
 | apps/api/dev.db | Persistent development database; Prisma default |
-| apps/api/prisma/test.db | Automated and migration regression tests |
+| apps/api/prisma/test.db | Existing database; not used by the API test runner |
 | apps/api/dev copy.db, apps/api/prisma/test copy.db, timestamped and named .bak files | Existing copies/backups; not assumed disposable |
 
 Run database scripts from apps/api. The wrapper requires explicit --target dev or --target test for status, verify, and backup. Status/verification open the selected DB read-only. Migration is restricted to dev and creates a timestamped backup first.
@@ -645,7 +645,7 @@ Run database scripts from apps/api. The wrapper requires explicit --target dev o
     pnpm db:backup -- --target dev
     pnpm db:migrate -- --target dev
 
-Migration changes dev.db; run only when intentionally applying a development migration. Never migrate test.db. The API test runner explicitly points to prisma/test.db, and tests write to that database. Do not run tests when database modification is prohibited unless an isolated disposable test DB workflow exists and is authorized. Safety scripts do not intercept every direct Prisma CLI command; do not bypass them casually.
+Migration changes dev.db; run only when intentionally applying a development migration. Never migrate test.db. The API test runner creates a unique SQLite database under the operating-system temporary directory, applies migrations there, runs API tests against it, and removes only the directory it created. It overrides any ambient DATABASE_URL. Direct API Vitest invocation is rejected unless runner-owned database markers are present. Do not bypass these protections casually.
 
 ## 12.3 Current web surface
 
@@ -690,18 +690,19 @@ Limit: arithmetic and criterion metadata exist, but callers supply scores/eviden
 ### SEC financial observations
 
 - SEC import supports active USD stocks on supported US exchanges; excludes ETFs, CDRs, and non-USD securities; defaults to five years and accepts 1–20.
-- Ticker lookup rejects ambiguous SEC ticker matches. Company facts reads configured us-gaap and ifrs-full tags, preserves reported values/provenance, reports unavailable metrics, and persists observations idempotently.
-- Quarter-normalization code can derive standalone quarters from compatible consecutive cumulative observations while preserving source observations.
+- Ticker lookup rejects ambiguous SEC ticker matches. Company Facts reads configured us-gaap and ifrs-full tags, preserves reported values/provenance, reports unavailable metrics, and persists immutable, content-fingerprinted observation versions idempotently.
+- Issuer-level normalized metrics are stored separately from raw observations and instruments. The pipeline normalizes annual, standalone-quarter, and instant facts, and derives supported additive standalone quarters from compatible cumulative observations while preserving every source link.
+- Normalization has deterministic revision selection and authoritative reconciliation. Incomplete imports do not withdraw existing selections; authoritative invalidation retains revisions and provenance while updating explicit selection status/reason.
 
-Limit: SEC route persists reported observations and returns derived quarters as a preview; it does not persist derived periods or normalize them into FinancialRecord. No currency/unit conversion or assessment integration exists. Automated DCF, PE/P/FCF/PEG, technical indicators, news, and forecast acquisition are absent.
+Limits: SEC Company Facts coverage is restricted to supported taxonomies/tags and does not expose every filing context. Currency/unit conversion and assessment integration are absent. EBITDA, free cash flow, and total debt remain unavailable rather than being calculated or aggregated. Automated DCF, PE/P/FCF/PEG, technical indicators, news, and forecast acquisition are absent.
 
 ### Schema and migrations
 
-Prisma schema includes instruments, basket versions/memberships, portfolio snapshots/positions, assessments/category scores/criteria, raw financial observations, normalized financial records, forecasts, valuation analyses, and news/evaluations. Migration history includes initial schema, news significance, active-basket protections, financial observations, basket review, and snapshot account/cash fields. Adapter and DB selection tests exist.
+Prisma schema includes instruments, issuer/provider identities, basket versions/memberships, portfolio snapshots/positions, assessments/category scores/criteria, immutable raw financial observation versions, normalized financial periods/metrics/revisions/source links, the provider-independent metric catalog, legacy FinancialRecord compatibility, forecasts, valuation analyses, and news/evaluations. Migration history includes initial schema, news significance, active-basket protections, financial observations, basket review, snapshot account/cash fields, and financial normalization. The financial normalization migration has been validated only against disposable SQLite databases; dev.db and the existing test.db were not migrated.
 
 ## 13.2 Not yet implemented as automated functionality
 
-The following approved requirements remain roadmap items: complete global and sector allocation engine (including 50/50, 60/40, 75/25 ceiling, conditional excess, category floors/caps); analysis-ready normalized financial history and adequacy/provenance workflow; automated fundamental calculations and valuation models; technical data/indicators; qualitative evidence workflow; forecast analysis; news collection/scoring/urgency; ETF-specific/composition analysis; screening, deep-assessment and reporting UI; portfolio allocation analysis and decision history.
+The following approved requirements remain roadmap items: complete global and sector allocation engine (including 50/50, 60/40, 75/25 ceiling, conditional excess, category floors/caps); financial-data adequacy/reporting workflow and integration with Fundamental & Quantitative assessment; automated fundamental calculations and valuation models; technical data/indicators; qualitative evidence workflow; forecast analysis; news collection/scoring/urgency; ETF-specific/composition analysis; screening, deep-assessment and reporting UI; portfolio allocation analysis and decision history.
 
 # 14. Agreed methodology reference
 
@@ -719,20 +720,20 @@ From repository root:
     pnpm typecheck
     pnpm test
 
-API database-aware tests and DB scripts should be run from apps/api. There, pnpm test invokes scripts/run-tests.ts and explicitly selects file:./prisma/test.db. Prefer it over root Vitest for API tests; the web package has no test script.
```

### Source chunk: `SPDE-REVIEW-002.md`

# SPDE Git Review

Commit: `d2dcf59546919dbcecb6a7b03e7d3c34ef64acda`
Chunk: 0002 of 0002

## Diff: M - docs/SPDE-PROJECT-STATUS.md - section 2 of 3

```diff
+From repository root, pnpm test runs the API suite through scripts/run-tests.ts, then runs the web suite. The API runner creates a fresh SQLite database in the OS temporary directory, applies migrations, overrides any ambient DATABASE_URL, and removes only its own directory. Direct API Vitest invocation without the runner is rejected.
 
-Earlier project history records a user report that Prisma generation, build, and tests passed after basket hardening. That is historical, not a fresh result. Build/tests were not rerun during this documentation audit: tests write to test.db, and this task prohibited database modification. Current build/test success is therefore not independently verified in this audit. Do not claim a fresh pass based on existing dist output. Re-run build when artifact-writing is permitted; run tests only when test DB writes are allowed or an isolated disposable test DB workflow is available.
+The financial data integrity stabilization verification is recorded in section 25.6. Earlier project history records a user report that Prisma generation, build, and tests passed after basket hardening; that remains historical rather than a fresh result.
 
 # 16. Development roadmap
 
 1. Basket review UI: list drafts/memberships, show identity and authorization status, permit explicit one-by-one approval, show validation errors, activate only valid drafts, and review archived versions. Use existing API and preserve the never-auto-authorize invariant.
 2. Portfolio workflow: improve TD import review/reporting as needed; preserve date, account, source, and provisional identity warnings. Resolve unknown/ambiguous exchange data without granting basket authorization. Do not assume cross-account aggregation.
 3. Instrument identity review for symbol, exchange, currency, share class, security type, and CDR status.
-4. Financial data pipeline: normalize SEC facts to analysis-ready annual/quarterly records with provenance and transparent treatment of derived values, units, and currency. Target five complete fiscal years and up to 20 quarters; honor the approved minimum-history and missing-data policy.
+4. Financial data pipeline: improve SEC metric/tag coverage and data adequacy reporting; integrate normalized metrics with Fundamental & Quantitative assessment only under the approved methodology. Target five complete fiscal years and up to 20 quarters; honor the approved minimum-history and missing-data policy.
 5. Implement calculation/evidence workflows for fundamentals, valuation, technical, qualitative, forecasts, and news; keep categories independent and expose evidence, coverage, confidence, and limitations.
 6. Implement the agreed portfolio allocation model and conflict reporting with boundary tests.
 7. Add screening, assessment scorecards, decision status, portfolio analysis, news monitoring, and historical comparison UI while leaving final decisions to the user.
-8. Add focused and end-to-end tests using only prisma/test.db; keep development records untouched.
+8. Add focused and end-to-end tests using only uniquely created disposable databases through the API test runner; keep development and existing test database records untouched.
 
 Target batches of about 20–25 securities where practical without skipping criteria or fabricating data. No paid AI API is assumed; keep deterministic core functionality independent of optional AI. Update this document when requirements are approved or implementation milestones are verified.
 
@@ -742,11 +743,11 @@ Target batches of about 20–25 securities where practical without skipping crit
 
 - The earlier status called basket review the immediate next end-to-end task. Source already implements the basket review lifecycle in the API; the missing piece is the web review interface and end-to-end usability.
 - The earlier roadmap described TD CSV portfolio import as future work. Source now includes a TD CSV preview/import UI and snapshot APIs, with provisional security identification that still requires review.
-- Source contains SEC EDGAR retrieval and raw observation persistence that the earlier implementation inventory did not describe. This is data acquisition, not a completed financial-analysis pipeline.
+- The original November 30 audit described SEC acquisition and raw persistence as incomplete analysis pipeline work. Section 25.5 records the subsequent verified normalization milestone; scoring and valuation integration remain unimplemented.
 - The old status records that a migration was applied to dev and test databases and that build/tests passed. Those are historical user-reported results; this audit inspected migration/source but did not rerun migrations, build, or tests.
 - The approved methodology leaves detailed Forecast & Expectations weights unspecified unless separately approved. Current seed code assigns equal one-third weights to Analyst Forecast, Management Guidance, and SPDE Projection. Record this as a source implementation choice that needs methodology confirmation before treating it as approved policy.
 - Approved shorthand categories include Technical and News; source/API labels are Market & Technical and News & Developments. Keep the labels consistent within an implementation and preserve the mapping in reports.
-- Root package scripts have safety/consistency gaps: root pnpm test invokes Vitest directly without the API runner's explicit test.db URL; use the API test script, which pins prisma/test.db. Root pnpm typecheck delegates recursively, but neither apps/api nor apps/web currently declares a typecheck script. The root dev command filters @spde/web while apps/web's package name is web; verify the workspace filter before relying on root pnpm dev. Do not resolve these configuration discrepancies as part of documentation-only work.
+- Root pnpm test now delegates to the isolated API runner and then the web suite. Root pnpm typecheck delegates recursively, but neither apps/api nor apps/web currently declares a typecheck script. The root dev command filters @spde/web while apps/web's package name is web; verify the workspace filter before relying on root pnpm dev.
 
 End of SPDE project reference — November 30, 2026
 
@@ -1003,3 +1004,17 @@ Remaining limitations:
 - No scoring, valuation, or investment-decision logic consumes these metrics yet.
 
 Recommended next step: review SEC metric/tag mapping coverage and identity-linking procedures before adding additional providers or wiring normalized metrics into the separately governed Fundamental & Quantitative assessment.
+
+## 25.6 Financial data integrity stabilization
+
+This update supersedes earlier status and test notes that describe the API test runner using `apps/api/prisma/test.db`.
+
+The following stabilization changes were implemented and verified:
+
+- Runtime metric-catalog seeding creates missing defaults without resetting existing definitions, mapping metadata, or disabled mappings.
+- Normalization reconciles prior selections only when the input is an authoritative, complete snapshot. Incomplete/default inputs do not withdraw metrics. Authoritative invalidation, reclassification, remapping, unmapping, and ambiguity update explicit selection status/reason while retaining immutable revisions and provenance.
+- Shared-issuer coverage verifies that two instruments associated with one issuer can access the same issuer-level normalized history without duplicating raw observations. `FinancialObservation.instrumentId` continues to identify the acquisition/import instrument.
```


## Diff: M - docs/SPDE-PROJECT-STATUS.md - section 3 of 3

```diff
+- API tests use a unique temporary SQLite database per run, apply migrations only there, and remove only that run's directory. The root test command invokes the isolated API runner before web tests; direct API Vitest invocation is guarded.
+- The SEC dimension-translation framework remains deferred until a provider requiring it is introduced. Selection status is mutable on the normalized metric; a separate append-only selection-decision history is not implemented.
+
+Verification: API TypeScript build passed during the stabilization implementation. The final root `pnpm test` run passed: API 22 files / 136 tests and web 2 files / 13 tests. Seven existing migrations were applied only to the API runner's newly created temporary SQLite database, and its temporary directory was removed. No migration was applied to `dev.db` or the existing `test.db`; no development or existing test database was modified.
```
