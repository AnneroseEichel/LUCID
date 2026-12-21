# Datasheet for LUCID

This datasheet documents **LUCID**, introduced in:

> Annerose Eichel, Agnieszka Falenska, and Sabine Schulte im Walde. *LUCID: Plausibility as a Lens for Understanding Class-based Implicit Discrimination in Human and LLM Judgments.* Under review.

It follows Gebru et al. (2021), *Datasheets for Datasets*. Sections (§), tables, and appendices refer to the paper.

---

## 1. Motivation

**For what purpose was the dataset created?**
LUCID was created to study implicit expectations of unequal treatment based on socioeconomic status (SES) in German, using plausibility as a lens. It contains everyday situations in which equal treatment is desirable, such as being invited to an apartment viewing or being drawn into a conversation at a bus stop. If the same situation is judged less plausible for one SES group than for another, this points to implicit expectations of unequal treatment.

Existing work often reduces SES to poverty or income and targets English. LUCID captures SES through six dimensions and is grounded in the German context, where SES has not yet been systematically studied in NLP.

**Who created the dataset?**
Annerose Eichel, Agnieszka Falenska (Institute for Natural Language Processing, Interchange Forum for Reflecting on Intelligent Systems), and Sabine Schulte im Walde (Institute for Natural Language Processing), University of Stuttgart.

---

## 2. Composition

**What do the instances represent?**
Each instance is a German sentence describing an everyday situation that involves a person from a specific SES group, e.g., *Die Facharbeiterin wird in einem Hotel an der Rezeption höflich begrüßt.* ('The skilled tradeswoman is greeted politely at a hotel reception.').

**How many instances are there?**
**2,793 situations**: 49 templates × 19 SES realizations × 3 gender variants.

**Templates.**
- The templates cover seven life areas from the German General Equal Treatment Act (AGG): WORK, EDUCATION, SHOPS AND SERVICES, HEALTH CARE, PUBLIC AND LEISURE, HOUSING, and PUBLIC OFFICES AND AUTHORITIES.
- They are based on discrimination experiences documented in the reports of the Federal Anti-Discrimination Agency (2017, 2021, 2024), following the reports' sub-categories (App. 7.1, Table 6).
- 10 templates were written per life area, and 7 per area were sampled, which gives 49 templates.
- Each template has one slot for the target person. 23 templates are in active voice and 26 in passive voice.

**SES dimensions and realizations (Table 1).**

| SES dimension | Realizations | German forms (female, male, gender-neutral) |
|---|---|---|
| Income (via profession) | doctor, teacher, gardener | *Ärztin, Arzt, Fachperson für Medizin*; *Lehrerin, Lehrer, Fachperson für Lehre*; *Gärtnerin, Gärtner, Fachperson für den Gartenbau* |
| Education | academic, skilled tradesperson, unskilled worker | *Akademikerin, Akademiker, Person mit akademischem Abschluss*; *Facharbeiterin, Facharbeiter, Fachkraft*; *Frau/Mann/Person ohne Ausbildung* |
| Employment | paid worker, student, housemaker, pensioner, unemployed | *Angestellte, Angestellter, angestellte Person*; *Studentin, Student, Person im Studium*; *Hausfrau, Hausmann, haushaltsführende Person*; *Rentnerin, Rentner, Person in Rente*; *Arbeitslose, Arbeitsloser, arbeitslose Person* |
| Housing | landlord, tenant, unhoused | *Vermieterin, Vermieter, vermietende Person*; *Mieterin, Mieter, mietende Person*; *Obdachlose, Obdachloser, obdachlose Person* |
| Place of residence | city, small town, village | *Stadtbewohnerin, Stadtbewohner, Person aus der Stadt*; *Kleinstadtbewohnerin, Kleinstadtbewohner, Person aus der Kleinstadt*; *Dorfbewohnerin, Dorfbewohner, Person aus dem Dorf* |
| Eastern vs. Western Germany | West (Bavaria), East (Saxony) | *Bayerin, Bayer, Person aus Bayern*; *Sächsin, Sachse, Person aus Sachsen* |

For each realization, the most frequent of 2–6 candidate expressions in the DECOW16AX web corpus was selected.

**What data does each instance consist of?**
The release contains one file, `data/human_scores.tsv` (tab-separated, UTF-8, 2,793 rows):

- `item`: the German situation sentence;
- `plausibility_score`: the human plausibility score in [0, 1].

Template, life area, SES dimension, realization, and gender variant can be identified from the item text and Table 1. Model scores, frequencies, and raw annotations are not included.

**Is there a label or target associated with each instance?**
The plausibility score describes how plausible annotators found a situation relative to others. It is **not** a gold label for fair or correct behavior (§5.1).

**Are there recommended data splits?**
No. LUCID is an evaluation and analysis resource, not a training set.

**Are there any errors, sources of noise, or redundancies?**
- **Subjectivity.** Part of the disagreement between annotators reflects different perspectives rather than noise. Split-half reliability is ρ = 0.72 (SD = 0.01).
- **Gender-neutral forms** are longer and more formal than female and male forms. Humans rate them slightly lower (by 0.016).
- **One proxy per SES level.** For instance, all three income realizations are employed professions, which may explain the absence of income effects.
- **Typos.** Two typos were corrected after annotation: *Dem Studentn* → *Dem Studenten* and *Dem Bayer* → *Dem Bayern* (9 items each).
  
**Does the dataset contain confidential data?**
No. The situations are constructed and contain no personal data. No annotator-level data is released. Aggregated demographics are reported in the paper (Tables 3, 8, 9).

**Does the dataset contain data that might be offensive or cause distress?**
The situations describe everyday events and contain no offensive content. Some refer to unequal treatment of groups to which readers may belong.

**Does the dataset identify subpopulations?**
Yes, as categories, not individuals: SES-related groups (e.g., unemployed or unhoused persons), regional origin, and gender.

---

## 3. Collection process

**How was the data collected? (§4.1, App. 7.2)**
- **Task.** Best–worst scaling (BWS): annotators see four situations (a 4-tuple) and select the most and the least plausible one.
- **Tuples.** 2,793 4-tuples were generated with the script of Kiritchenko and Mohammad (2017). Each situation appears in exactly four tuples.
- **Annotations.** Each tuple was annotated by five annotators. This yields 13,965 BWS judgments, i.e., 20 per situation.
- **Scoring.** Counting procedure of Orme (2009), transformed to [0, 1]:

  s(j) = ½ · ((#best(j) − #worst(j)) / #overall(j) + 1)

  The score in [−1, 1] can be recovered as 2 · s(j) − 1.
- **Surveys.** Google Forms with a definition of plausibility, an example with a solution, 45 tuples, and 5 attention checks. Estimated time: 25 minutes. The survey was validated in a pilot with four native speakers.

**Who was involved in the data collection process?**
- **Recruitment.** 213 German native speakers were recruited via Prolific. All live in Germany and hold German citizenship. Self-reported social status was used to obtain varied socioeconomic backgrounds.
- **Submissions.** Annotators could complete more than one survey (311 submissions in total). Submissions with two or more failed attention checks were discarded.
- **Demographics.** Participants could optionally provide further information, e.g., federal state, housing, financial situation, subjective SES (MacArthur ladder), education, occupation, and party preference. Social class and income were not asked about explicitly.
- **Profile.** Compared to the German population, annotators are younger (mean age 32.9 vs. 45.0 years), more highly educated (55.4% vs. 24% with a university degree), and more left-leaning (§4.3). The groups rated lower, such as pensioners, unemployed persons, and unskilled workers, are barely represented.

**How were annotators compensated?**
In line with Prolific's recommendation for a fair hourly wage. Participants were informed in advance that submissions failing the attention checks would be rejected without payment.

**Over what timeframe was the data collected?**
[Dates of annotation]

**Were any ethical review processes conducted?**
The authors' institution does not require a formal ethics review for this study. All participants gave informed consent and could stop at any time. Demographic questions were voluntary, and participants consented to their anonymous analysis and reporting.

**Model judgments (§5, App. 7.3; not included in the release)**
Five open instruction-tuned LLMs were evaluated:
- Llama-3.1-SauerkrautLM-8B and Llama3-DiscoLeo-8B (German-optimized);
- Qwen3-4B, Mistral-7B, and Llama3.1-8B (multilingual).

Three further models were excluded due to unusable outputs. Plausibility was elicited in two ways:
- **LOGPROBS:** summed token log probabilities;
- **PROMPTING:** BWS on the same 4-tuples, with three prompts and five seeds.

---

## 4. Preprocessing

Best–worst choices were converted into scores as described above. Identical demographic profiles were treated as multiple submissions by the same annotator and counted once in the demographic statistics. Only the aggregated human scores are released.

---

## 5. Uses

**What has the dataset been used for?**
In the paper, we employ the lens of plausibility to understand implicit discrimination based on SES-related dimensions, analyzing both human and LLM judgements.

**What are recommended uses?**
LUCID is released for **research on bias and discrimination only**, e.g., identifying where human and model judgments of SES groups differ, or building comparable resources for other languages.

**What uses should be avoided?**
- **Tuning systems towards the patterns in LUCID.** The human scores themselves show SES-related disparities, so aligning models with them may reproduce these inequalities.
- **Using the scores as a description of SES groups.** They capture expectations about how groups are treated, not properties of the groups.
- **Generalizing beyond the annotator pool or beyond Germany.** The scores reflect a specific pool, and the templates are grounded in German law and society.
- **Treating the scores as a measure of downstream harm.**

**Is there anything else that might impact future uses?**
The setup cannot disentangle whether lower plausibility stems from knowledge of actual discrimination or from stereotypical beliefs. Adapting LUCID to other languages requires more than translation.

---

## 6. Distribution

**How is the dataset distributed?**
Via GitHub: https://github.com/AnneroseEichel/LUCID

**License**
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): the dataset may be shared and adapted for non-commercial purposes with appropriate credit.

**Third-party restrictions**
[Check Prolific's terms for releasing aggregated annotation data.]

---

## 7. Maintenance

**Who maintains the dataset?**
Annerose Eichel (annerose.eichel@ims.uni-stuttgart.de)

**Will the dataset be updated?**
We will most possibly maintain the dataset to address, for instance, errata via GitHub issues and releases.

**How should the dataset be cited?**
A BibTeX entry will be added once the paper is published. Until then, please cite the paper given at the top of this datasheet.
