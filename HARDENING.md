<!-- markdownlint-disable -->

# Hardening Report: jimschubert--labeler-action/v2.1.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **jimschubert--labeler-action/v2.1.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of an immutable sha256 digest: `image: docker://jimschubert/labeler-action:v2`. Whoever controls the tag can repoint it and change the code that runs. Pin it to a digest, e.g. docker://jimschubert/labeler-action@sha256:<digest> # v2.

Locations:

- `action.yml:32`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 623e14c..4add184 100644
--- a/action.yml
+++ b/action.yml
@@ -29,5 +29,5 @@ branding:
   color: 'orange'
 runs:
   using: docker
-  image: docker://jimschubert/labeler-action:v2
+  image: docker://jimschubert/labeler-action:v2@sha256:42e1eb913489d4ba52aad1f4713d9d529de04cc9f3147c0fca77cbbbab8279ab
   # image: Dockerfile

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://jimschubert/labeler-action:v2@sha256:42e1eb913489d4ba52aad1f4713d9d529de04cc9f3147c0fca77cbbbab8279ab. This re-applies the earlier harden's digest and keeps the docker:// scheme and the v2 tag in the reference. I did not use the digest a fresh lookup returned. Right now the v2 tag resolves to sha256:ba0a3496e3fdbfb076f603515d1550c73f07865cfe54d5a12d3cf334240b7ab8, which means the tag has moved since the earlier harden, likely to a newer release. So I kept the digest from the earlier harden to match the build this mirror version is based on. A lookup this run can't confirm that digest. It also isn't the image published under the exact v2.1.3 tag, which is sha256:3f5aaef46d45fd85bac35284148ade620fc6fe0685b5c7811294cd732b7888b0. Pinning to that one instead is an option if you want to follow upstream_version strictly.

