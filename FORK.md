# DigitecGalaxus fork

Branch `dg-main` of [DigitecGalaxus/terraform-provider-pangolin-stackopshq](https://github.com/DigitecGalaxus/terraform-provider-pangolin-stackopshq) is [stackopshq/terraform-provider-pangolin](https://github.com/stackopshq/terraform-provider-pangolin) `main` plus the changes below. [tf-pangolin](https://github.com/DigitecGalaxus/tf-pangolin) builds the provider from a pinned commit of this branch (`PANGOLIN_COMMIT` in its `Makefile`).

Every change carried here has a row. Drop a change from the branch, and its row from this file, once upstream `main` contains it; switch tf-pangolin to the registry release once this table is empty.

| Change | Commits | Upstream | Why we carry it |
| --- | --- | --- | --- |
| `pangolin_role_client_settings` resource and data source | `feat(role): add pangolin_role_client_settings resource and data source` | open: [stackopshq#88](https://github.com/stackopshq/terraform-provider-pangolin/pull/88); ported from [chang196700/terraform-provider-pangolin#2](https://github.com/chang196700/terraform-provider-pangolin/pull/2) | The reason for this fork: tf-pangolin pushes the internal DNS servers and split DNS domains to every client of the Member role (Pangolin 1.27.0+, licensed). |
| Role delete never promotes members to Admin, `replacement_role_id` | the three `fix(role)` / `feat(role)` commits by Sylvain | [stackopshq/terraform-provider-pangolin#82](https://github.com/stackopshq/terraform-provider-pangolin/pull/82), open | Upstream moves a deleted role's members to the first other role, usually Admin. tf-pangolin deletes group roles whenever a use case drops one, which would make their members Pangolin admins. |
| IdP `variant` read from the OIDC config block | `fix(idp): read variant from the OIDC config block` | [stackopshq/terraform-provider-pangolin#63](https://github.com/stackopshq/terraform-provider-pangolin/pull/63), closed unmerged | Upstream reads the variant from a field the single GET leaves empty and reports every Azure IdP as `oidc`, so tf-pangolin's two Azure IdPs show a diff on every plan. Conflicts with the merged #61 are resolved to `normalizeIDPVariant(oidcCfg.Variant)`. |
