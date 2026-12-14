# Supplementary material

This folder holds supplementary material for the TCC paper on JSERD Monitoring.

The rule labels R1 to R17 and the requirement labels FR01 to FR08 and NFR01 to NFR05 are those of the paper.
The code names each rule by its event or finding kind (for example `overdue_review`).

| File | Content |
|------|---------|
| [data-model.md](data-model.md) | The PocketBase collections that remain after all migrations run, as an ER diagram and one table per collection. |
| [state-machines.md](state-machines.md) | The cycle lifecycle, the review assignment transitions that become events, and the other status lifecycles in the code. |
| [use-cases.md](use-cases.md) | The actors that exist in the code and the use cases each one starts or receives. |
| [dsm.md](dsm.md) | A Design Structure Matrix of the Go packages under `src/server/internal`, from their real imports. |
| [ojs-mapping.md](ojs-mapping.md) | How each OJS report column and REST API field that the code reads maps to internal fields, with the parser file and line. |
