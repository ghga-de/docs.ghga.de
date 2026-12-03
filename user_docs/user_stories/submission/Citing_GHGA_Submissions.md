# Citing GHGA & Journal Requirements

To reference a study included in the GHGA Archive in publications or other media, please always reference the study accession, e.g. `GHGAS12079965883832`. This accession number serves as umbrella for all datasets included in the related [study](../../metadata/entities.md#study).


## Data Availability Statement

 We recommend using the following statement to reference the data deposition in journals:

!!! note "Data Availability Statement"

      The data generated in this study are available via controlled access in the German Human Genome-Phenome Archive (GHGA, [data.ghga.de](https://data.ghga.de)) under the GHGA Accession https://data.ghga.de/study/GHGAS12079965883832. Further details, including the data access policy for the study, can be found there.

This statement contains a stable URL to the study. This link and the study will be maintained and can both be cited.

### Structure of GHGA Accessions

!!! info 

    GHGA assigns persistent identifiers to studies, datasets and experimental metadata. The study accession is the top-level namespace: all other accessions of a study start with it.

    | Entity | Example | Structure |
    |---|---|---|
    | Study | <code class="acc">GHGA.<span class="acc-year">26</span>.<span class="acc-random">A7B</span>.<span class="acc-version">1</span></code> | <code class="acc">GHGA.<span class="acc-year">{year}</span>.<span class="acc-random">{random}</span>.<span class="acc-version">{version}</span></code> |
    | Dataset | <code class="acc">GHGA.26.A7B.1.DS.<span class="acc-suffix">A91</span></code> | <code class="acc">{study accession}.DS.<span class="acc-suffix">{random}</span></code> |
    | Experimental metadata (e.g. a Sample) | <code class="acc">GHGA.26.A7B.1.<span class="acc-suffix">SAMPLE_G</span></code> | <code class="acc">{study accession}.<span class="acc-suffix">{alias}</span></code> |

    - <code class="acc"><span class="acc-year">{year}</span></code>: the year in which the metadata were accessioned (two digits)
    - <code class="acc"><span class="acc-random">{random}</span></code>: a randomly assigned code
    - <code class="acc"><span class="acc-version">{version}</span></code>: the version of the study
    - <code class="acc"><span class="acc-suffix">{alias}</span></code>: the part that identifies the dataset (a random code after `DS`) or the metadata entry (the alias you gave it in your submission)

    When citing your data, always use the study accession.

    Accessions created before November 2026 use the previous, flat schema: `GHGA`, followed by one letter for the entity (e.g. `S` for a study, `D` for a dataset) and 14 digits, such as the study accession `GHGAS12079965883832` above.

## Federated EGA and GHGA as an Approved Data Repository

The European Genome-phenome Archive (EGA) is a repository widely accepted by journals for the deposition of human omics data. In order to better address some of the data protection and legal challenges that researchers have faced when depositing data there, the EGA has started to move to a federated model, the [Federated EGA (FEGA) network](https://ega-archive.org/about/projects-and-funders/federated-ega/), whereby national nodes work with the central EGA to support the archival of omics data. GHGA is Germany's national node in the FEGA network. Several journals have accepted GHGA as the sole repository for human omics data under controlled access, see a list [here](../../ghga-citations.md).

Please note that GHGA accessions are not yet synchronised with the central EGA catalogue, and GHGA metadata are not yet discoverable through the EGA portal. This integration is planned but still under development. If a journal editor asks for an EGA accession or for deposition in EGA, see the FAQ *[Is GHGA an accepted repository for journal publications?](../../faq.md#is-ghga-an-accepted-repository-for-journal-publications)* for suggested wording you can use in your reply.

GHGA can also be found on [re3data.org](https://www.re3data.org/repository/r3d100014563) and [FAIRsharing.org](https://fairsharing.org/6353).

## Additional Journal Requirements

Below are common journal requirements related to data availability statements and reviewer access, with suggested wording you can reuse or adapt for your manuscript.

### Specification of reasons for controlled access

**A:** Outline the rationale in the Data Access Policy section of the non-personal metadata you submitted to GHGA and cite that metadata in your manuscript.

### Fully linkable data URLs

**A:** Reference the study using its GHGA Study Accession URL, for example https://data.ghga.de/study/GHGAS12079965883832.

### Timeframe for gaining access

**A:** The Data Submitter defines how Data Requesters may obtain access. If a journal requests this information, include an expected processing timeframe for Data Access Requests in your data availability statement.

### Authorship expectations

**A:** Some Data Submitters require Data Requesters to include the Data Submitter as a co-author. When depositing data with GHGA, check your institution's policy and include any applicable authorship requirements in the Data Access Policy.

### Anonymous reviewer access

**A:** GHGA does not provide a dedicated anonymous reviewer access mechanism. We distinguish between:

- **Non-personal (public) metadata:** Once a study is released on the GHGA Data Portal, its non-personal metadata (such as the study description) are publicly available. Reviewers can view the study via the Data Portal without revealing their identity. The non-personal metadata can be downloaded as an Excel file as proof of upload using the GHGA Study Accession, e.g. https://data.ghga.de/api/rts/studies/GHGAS12079965883832
- **Controlled-access research data:** Underlying research data are not publicly accessible. Access is granted only via [controlled access](../accessing_data.md). Each reviewer — or any other user — must submit an individual <general:Data Access Request (DAR)|data access request>, which is evaluated by the responsible <general:Data Access Committee (DAC)>. GHGA does not influence DAC decisions.