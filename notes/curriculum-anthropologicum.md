---
title: "Curriculum anthropologicum"
Aliases: [ "#biosync/Lernpläne/Curriculum_anthropologicum" ]
---

ca_brainstorming.excalidraw

## Sinn

Übergreifend zu Bildungsprogrammen wie Studium und Weiterbildung, habe ich ein Curriculum erstellt, das meiner kontinuierlichen lebenslangen Weiterbildung dient. 
Mit diesen Themen möchte ich mich mein Leben lang immer wieder mit Durchlesen von alten Notizen/Ankis & Büchern auseinandersetzen und zyklisch in Form einer Lernspirale in Anki wiederholen. 

*Ziel*: Ein guter Arzt werden. 

**Methoden**: s.u.

**Prinzip**:
- alle Module zyklisch intensiv durcharbeiten, danach abhaken, das sind auch die “daily ankis”
- **wichtig**: alles, was unwesentlich ist (für o.g. Ziel) o. uninteressant ist → Tag entfernen!
- die Module sollten mutually exclusive sein, damit die Idee mit den Zyklen funktioniert & nicht aufgrund des Workloads zusammenbricht

>[!link] Lernplan
>- ca_checklist
^checklist

>[!todo] Aufgaben
>- x" & "#Module" ineinander integrieren #todo 
>- [ ] im #biosync/Lernpläne/Curriculum_anthropologicum Tag ist noch viel zu viel unnötiger shit drinne, der den u.g. Bedingungen nicht entspricht → bitte (im Laufe des Lernens) aufräumen #todo 
>	- [x] für Innere erledigt
>- [ ] im Laufe des Lernens: in einigen Semestern habe ich nicht so sehr an CA gedacht. Notes durchgehen & passende Ankis mit CA ergänzen #todo 
>- [ ] Unterlagen aus Gesprächsführung & MPMS2 backuppen #todo 
>- [ ] w/ haiku clickable curriculum erstellen für dendrite #todo 

## Module

Im Sinne von [berufliche Ziele](<obsidian://vault/Life 2.0/Was will ich werden>), nur Dinge, die mich interessieren -> 5 Module:
- ZEN: zentrale Konzepte & klinisch relevante Aspekte zu Molekularbiologie/Genetik, Zellbiologie, Embryologie/Evolutionsbiologie
- CHEM: zentrale Konzepte & klinisch relevante Aspekte zu Biochemie, organische Chemie, Pharmakologie, Labormedizin
- CORE: Physiologie, Innere Medizin/Pathologie gem. meiner statistischen Analyse der GBD-Studie
- NEURO: klinische Neurowissenschaften
- nicht zum Auswendiglernen, eher Nachlesen & Weiterbilden
	- EBM: Biostatistik, Wissenschaftstheorie, Forschungsmethoden
	- SOPHOS: wichtigste Aspekte Philosophie/Geschichte/GTE bzgl. Medizin & ggf. Sprachen
- SKILL: Arzt-Patienten-Beziehung/Psychotherapie, praktische Skills, Bildgebung, Sozialmedizin

### Umsetzung in Anki

| Zyklen | Module           |
|:------ |:---------------- |
| 1      | CORE             |
| 2      | NEURO            |
| 3      | CORE+NEURO       |
| 4      | SKILL            |
| 5      | CORE+NEURO+SKILL |
| 6      | CHEM             |
| 7      | CHEM+ZEN         |

>[!tip]- abgespeckte Variante für Studium
>1. Innere
>2. Neuro
>3. Skills

### SOPHOS: anthropologisches Fundament

- Allgemeinwissen zu humanities Aspekten zur Medizin, die das ethische Fundament und Identität des Fachs bilden

#### relevante Notizen

- "Theorie der Medizin" & children
- "Geschichte der Medizin":
	- "Geschichte der Biomedizinischen Forschung" & children
	- "Geschichte der Neurowissenschaften" & children

### BIO: Molekularbiologie/Genetik, Zellbiologie, Embryologie/Evolutionsbiologie

#### weitere Inhalte

- allgemeine Tumorpathologie
- HUG

##### HUG

**HUGHits**: 
- HUG-Hits: häufigste genetische Erkrankungen, diejenigen, die für das Verständnis von anderen Aspekten relevant sind und solche mit neurowissenschaftlichem Bezug
    - Trisomie 21
    - Lesch-Nyhan-Syndrom
    - Ataxia teleangiectasia
    - Ulrich-Turner-Syndrom
    - Morbus Wilson

### CHEM: Biochemie, organische Chemie, Pharmakologie, Labormedizin

- **Prinzip**: Konzepte, klinische Relevanz & Wirkungen > Stoffwechselwege & Strukturformeln

#### Pharmakologie

- nicht jedes einzelne Medikament, sondern:
	- allgemeine Pharmakologie
	- Medis, die jeder Arzt kennen sollte
	- Medis meines Fachbereichs bzw. solche, die Wechselwirkungen mit diesem haben können
	- Pareto-Prinzip: statistisch top 80% am häufigsten genutzte Medis
		- Gedanken zu Nebenwirkungen: ggf. nicht für jedes einzelne Medi, sondern Übersichts-Karteikarten, die UAWs von mehreren Medis einer Familie zusammenfassen (z.B. Chemo-Man)

### CORE: Physiologie, Innere Medizin & Pathologie

#### Physiologie

- grundlagenwissenschaftliches Allgemeinwissen/Verständnis (gilt auch für CHEM & BIO)
	- kostbare alte Unterlagen: PreMedical, BC, Physio, Embryo, OneNote-Learning-Journal

##### Immunologie

- **Prinzip**: Verständnis > Details (Wer sind die Akteure des Immunsystems & wie interagieren sie miteinander?)
- Mikrobiologie
	- nur die häufigsten/wichtigsten Erreger & Sachen, die ich cool finde

#### Innere Medizin/Pathologie

- Top 80% der globalen <u>häufigsten</u> & <u>schwersten</u> bewirkende *internistische* (inkl. infektiologische Erkrankungen & Autoimmunerkrankungen), *fächerübergreifende* Erkrankungen bzw. Erkrankungen der *klinischen* Fächer (Derma, Gyn etc.)
    - Schwerpunkt: Pathophysiologie/Verständnis (Pathologie)!

##### Vorgehen

- mittels [Global Burden of Disease-Studie](<obsidian://vault/Hüseyins digitales Gehirn/Biomedizinische Forschung/Methodenlehre/Studien/Global Burden of Disease Study>)
	- https://chatgpt.com/c/68318865-fe34-800e-9e6a-87521c224a01 
		1. vollständige CSV aus allen Level 3 causes erstellen mittels GBD-Results tool der IHME: IHME-GBD_2021_DATA-df744d9a-1 1 
		2. #Komputation
		3. mittels LLM Liste an 80% globalen DALYs ausmachenden der Level 3 causes erstellen anhand der generierten CSV
		4. in Anki für jedes Item einen Subtag erstellen basierend auf
			- s. [OrTa](<obsidian://vault/Hüseyins digitales Gehirn/utilities/!tag_pages/Die Organsystem-Tabelle>) für Lernresourcen -> eigenen Notizen ([Obsidian](<obsidian://vault/Hüseyins digitales Gehirn/Mensch & Natur/Mensch & Natur>))
				- zum Lernen könnten die #Level 4 Causes für die jeweiligen Erkrankungen hilfreich sein
					- hier sind wirklich alle cause-level: IHME-GBD_2021_DATA-7f355be6-1 1 

###### Komputation

📊 **2. Compute the Total DALYs**

I summed all the DALY values provided in the list to get the total DALY burden of those diseases:

![Pasted image 20250525120514](../assets/pasted-image-20250525120514.png)

This is the **cumulative total** from the top 18 diseases in the dataset.

➕ **3. Calculate Cumulative DALYs per Disease**

For each disease, I added up the DALYs from the top of the list down to that disease, yielding a **running total (cumulative DALYs)**.

Example:
-   After COVID-19: 212.0 million
-   After Neonatal disorders: 212.0 + 186.3 = 398.3 million
-   ...    
-   After Lung cancer (the 18th disease): 1798.7 million

📈 **4. Compute Cumulative Percentage**

For each cumulative total, I divided it by the **overall sum of all DALYs in the dataset** and converted it into a percentage:

![Pasted image 20250525120546](../assets/pasted-image-20250525120546.png)

Then I checked **how many diseases are needed to reach ~80%**. The 18th disease, Lung cancer, brings the cumulative total to **78.76%** of the total DALYs represented in this subset of diseases.

##### Resultat

###### 80% der globalen DALYs / Pareto-Prinzip

- für 2021 gilt folgende Top 80%: Level_3_Causes_-_Top_80_Percent_DALYs 
  bzw.:

| Cause | DALYs | Cumulative % DALYs |
|---|---:|---:|
| COVID-19 | 212,009,596 | 9.02% |
| Ischemic heart disease | 188,360,557 | 17.03% |
| Neonatal disorders | 186,366,012 | 24.95% |
| Stroke | 160,457,221 | 31.78% |
| Lower respiratory infections | 82,534,841 | 35.29% |
| Chronic obstructive pulmonary disease | 79,779,695 | 38.68% |
| Diabetes mellitus | 78,938,587 | 42.04% |
| Low back pain | 70,156,962 | 45.02% |
| Depressive disorders | 56,330,361 | 47.42% |
| Malaria | 55,174,061 | 49.77% |
| Congenital birth defects | 52,325,333 | 51.99% |
| Headache disorders | 47,975,675 | 54.03% |
| Tuberculosis | 46,977,463 | 56.03% |
| Tracheal, bronchus, and lung cancer | 46,536,272 | 58.01% |
| Chronic kidney disease | 44,453,684 | 59.90% |
| Falls | 43,804,123 | 61.76% |
| Anxiety disorders | 42,509,645 | 63.57% |
| HIV/AIDS | 40,266,792 | 65.28% |
| Self-harm | 33,525,091 | 66.71% |
| Dietary iron deficiency | 32,315,751 | 68.08% |
| Blindness and vision loss | 29,163,993 | 69.32% |
| Interpersonal violence | 26,829,607 | 70.47% |
| Hypertensive heart disease | 25,462,185 | 71.55% |
| Colon and rectum cancer | 24,401,100 | 72.59% |
| Oral disorders | 23,239,421 | 73.57% |
| Stomach cancer | 22,786,633 | 74.54% |
| Asthma | 21,422,860 | 75.45% |
| Osteoarthritis | 21,304,566 | 76.36% |
| Breast cancer | 20,635,718 | 77.24% |
| Neck pain | 20,415,497 | 78.11% |
| Alcohol use disorders | 16,980,984 | 78.83% |
| Drowning | 15,697,285 | 79.50% |

```chart
type: bar
labels: [COVID-19, Ischemic heart disease, Neonatal disorders, Stroke, Lower respiratory infections, COPD, Diabetes, Low back pain, Depression, Malaria, Congenital defects, Headache, Tuberculosis, Lung cancer, Kidney disease, Falls, Anxiety, HIV/AIDS, Self-harm, Iron deficiency, Vision loss, Violence, Hypertensive heart disease, Colorectal cancer, Oral disorders, Stomach cancer, Asthma, Osteoarthritis, Breast cancer, Neck pain, Alcohol use, Drowning]
series:
  - title: DALYs
    data: [212009596, 188360557, 186366012, 160457221, 82534841, 79779695, 78938587, 70156962, 56330361, 55174061, 52325333, 47975675, 46977463, 46536272, 44453684, 43804123, 42509645, 40266792, 33525091, 32315751, 29163993, 26829607, 25462185, 24401100, 23239421, 22786633, 21422860, 21304566, 20635718, 20415497, 16980984, 15697285]
tension: 0.2
width: 100%
labelColors: true
fill: false
beginAtZero: true
bestFit: false
bestFitTitle: undefined
bestFitNumber: 0
```

###### 90% der globalen DALYs

- Bemerke: geht nicht in die Komputation der ParetoTabelle ein
- für 2021 gilt folgende Top 90%: Top_90_Percent_DALYs
  bzw.:

| Cause | DALYs | Cumulative % DALYs |
|---|---:|---:|
| COVID-19 | 212,009,596 | 9.02% |
| Ischemic heart disease | 188,360,557 | 17.03% |
| Neonatal disorders | 186,366,012 | 24.95% |
| Stroke | 160,457,221 | 31.78% |
| Lower respiratory infections | 82,534,841 | 35.29% |
| Chronic obstructive pulmonary disease | 79,779,695 | 38.68% |
| Diabetes mellitus | 78,938,587 | 42.04% |
| Low back pain | 70,156,962 | 45.02% |
| Depressive disorders | 56,330,361 | 47.42% |
| Malaria | 55,174,061 | 49.77% |
| Congenital birth defects | 52,325,333 | 51.99% |
| Headache disorders | 47,975,675 | 54.03% |
| Tuberculosis | 46,977,463 | 56.03% |
| Tracheal, bronchus, and lung cancer | 46,536,272 | 58.01% |
| Chronic kidney disease | 44,453,684 | 59.90% |
| Falls | 43,804,123 | 61.76% |
| Anxiety disorders | 42,509,645 | 63.57% |
| HIV/AIDS | 40,266,792 | 65.28% |
| Self-harm | 33,525,091 | 66.71% |
| Dietary iron deficiency | 32,315,751 | 68.08% |
| Blindness and vision loss | 29,163,993 | 69.32% |
| Interpersonal violence | 26,829,607 | 70.47% |
| Hypertensive heart disease | 25,462,185 | 71.55% |
| Colon and rectum cancer | 24,401,100 | 72.59% |
| Oral disorders | 23,239,421 | 73.57% |
| Stomach cancer | 22,786,633 | 74.54% |
| Asthma | 21,422,860 | 75.45% |
| Osteoarthritis | 21,304,566 | 76.36% |
| Breast cancer | 20,635,718 | 77.24% |
| Neck pain | 20,415,497 | 78.11% |
| Alcohol use disorders | 16,980,984 | 78.83% |
| Drowning | 15,697,285 | 79.50% |
| Drug use disorders | 15,562,162 | 80.16% |
| Schizophrenia | 14,816,611 | 80.79% |
| Meningitis | 14,511,046 | 81.41% |
| Idiopathic epilepsy | 13,877,827 | 82.00% |
| Rheumatic heart disease | 13,426,369 | 82.57% |
| Esophageal cancer | 12,999,265 | 83.12% |
| Liver cancer | 12,887,652 | 83.67% |
| Endocrine, metabolic, blood, and immune disorders | 12,862,748 | 84.21% |
| Hemoglobinopathies and hemolytic anemias | 11,920,416 | 84.72% |
| Protein-energy malnutrition | 11,826,131 | 85.22% |
| Cardiomyopathy and myocarditis | 11,653,958 | 85.72% |
| Autism spectrum disorders | 11,544,038 | 86.21% |
| Pancreatic cancer | 11,316,963 | 86.69% |
| Leukemia | 10,982,836 | 87.16% |
| Exposure to mechanical forces | 10,315,631 | 87.60% |
| Cervical cancer | 9,911,653 | 88.02% |
| Brain and central nervous system cancer | 8,912,595 | 88.40% |
| Conflict and terrorism | 8,727,823 | 88.77% |
| Fire, heat, and hot substances | 8,470,611 | 89.13% |
| Atrial fibrillation and flutter | 8,358,894 | 89.49% |
| Dermatitis | 8,177,102 | 89.83% |

##### Update 2026

- ergänzt um
	- globale Prävalenzdaten: IHME-GBD_2023_DATA-9a155e57-1
	- western europe
		- Prävalenz: IHME-GBD_2023_DATA-023eb668-1
		- DALY: IHME-GBD_2023_DATA-201844c2-1

###### globale Top 80% Prävalenzen

| Cause                                             | Prevalence (N)     | Cumulative % |
|---------------------------------------------------|--------------------|--------------|
| Oral disorders                                    | 3,733,741,000      | 10.73%       |
| Headache disorders                                | 2,883,945,000      | 19.02%       |
| Hemoglobinopathies and hemolytic anemias          | 2,244,927,000      | 25.47%       |
| Tuberculosis                                      | 1,896,072,000      | 30.92%       |
| Age-related and other hearing loss                | 1,701,262,000      | 35.81%       |
| Cirrhosis and other chronic liver diseases        | 1,684,020,000      | 40.65%       |
| Gynecological diseases                            | 1,574,819,000      | 45.18%       |
| Dietary iron deficiency                           | 1,420,544,000      | 49.26%       |
| Falls                                             | 1,227,320,000      | 52.79%       |
| Sexually transmitted infections excl. HIV         | 1,104,634,000      | 55.96%       |
| Upper digestive system diseases                   |   881,087,000      | 58.50%       |
| Chronic kidney disease                            |   830,029,000      | 60.88%       |
| Blindness and vision loss                         |   779,273,000      | 63.12%       |
| Intestinal nematode infections                    |   745,389,000      | 65.26%       |
| Osteoarthritis                                    |   635,390,000      | 67.09%       |
| Low back pain                                     |   634,889,000      | 68.92%       |
| Diabetes mellitus                                 |   560,740,000      | 70.53%       |
| Other musculoskeletal disorders                   |   503,955,000      | 71.98%       |
| Endocrine, metabolic, blood, and immune disorders |   471,664,000      | 73.33%       |
| Anxiety disorders                                 |   469,795,000      | 74.68%       |
| Vitamin A deficiency                              |   453,285,000      | 75.98%       |
| Dermatitis                                        |   429,063,000      | 77.22%       |
| Asthma                                            |   362,660,000      | 78.26%       |
| Fungal skin diseases                              |   351,843,000      | 79.27%       |
| Other unintentional injuries                      |   346,461,000      | 80.27%       |

###### west-europäische DALYs

| Cause                                             | DALYs (N)   | Cumulative % |
|---------------------------------------------------|-------------|--------------|
| Ischemic heart disease                            | 9,272,217   |  6.62%       |
| Falls                                             | 7,446,967   | 11.94%       |
| Low back pain                                     | 6,417,489   | 16.52%       |
| Alzheimer's disease and other dementias           | 5,566,991   | 20.50%       |
| Stroke                                            | 5,549,496   | 24.46%       |
| Tracheal, bronchus, and lung cancer               | 5,483,032   | 28.38%       |
| Anxiety disorders                                 | 4,518,080   | 31.61%       |
| Chronic obstructive pulmonary disease             | 4,024,685   | 34.48%       |
| Diabetes mellitus                                 | 3,978,468   | 37.32%       |
| Depressive disorders                              | 3,866,968   | 40.08%       |
| Headache disorders                                | 3,255,702   | 42.41%       |
| Colon and rectum cancer                           | 3,087,309   | 44.61%       |
| Age-related and other hearing loss                | 2,759,738   | 46.58%       |
| Chronic kidney disease                            | 2,366,852   | 48.28%       |
| Breast cancer                                     | 2,337,116   | 49.94%       |
| Other musculoskeletal disorders                   | 2,212,973   | 51.52%       |
| Osteoarthritis                                    | 2,187,179   | 53.09%       |
| Pancreatic cancer                                 | 1,966,477   | 54.49%       |
| Gynecological diseases                            | 1,949,059   | 55.88%       |
| Self-harm                                         | 1,920,650   | 57.26%       |
| Cirrhosis and other chronic liver diseases        | 1,888,309   | 58.60%       |
| Lower respiratory infections                      | 1,829,112   | 59.91%       |
| Oral disorders                                    | 1,821,138   | 61.21%       |
| Neck pain                                         | 1,693,967   | 62.42%       |
| COVID-19                                          | 1,638,175   | 63.59%       |
| Prostate cancer                                   | 1,536,767   | 64.69%       |
| Atrial fibrillation and flutter                   | 1,530,235   | 65.78%       |
| Alcohol use disorders                             | 1,467,989   | 66.83%       |
| Asthma                                            | 1,447,981   | 67.86%       |
| Other cardiovascular and circulatory diseases     | 1,390,420   | 68.86%       |
| Endocrine, metabolic, blood, and immune disorders | 1,369,235   | 69.83%       |
| Hypertensive heart disease                        | 1,335,255   | 70.79%       |
| Environmental heat and cold exposure              | 1,322,430   | 71.73%       |
| Drug use disorders                                | 1,276,094   | 72.64%       |
| Neonatal disorders                                | 1,257,057   | 73.54%       |
| Road injuries                                     | 1,238,326   | 74.43%       |
| Parkinson's disease                               | 1,087,547   | 75.20%       |
| Stomach cancer                                    | 1,081,069   | 75.97%       |
| Brain and central nervous system cancer           |   986,880   | 76.68%       |
| Schizophrenia                                     |   950,701   | 77.36%       |
| Liver cancer                                      |   948,997   | 78.04%       |
| Congenital birth defects                          |   947,384   | 78.71%       |
| Gallbladder and biliary diseases                  |   944,687   | 79.39%       |
| Leukemia                                          |   920,610   | 80.05%       |

###### west-europäische Prävalenzen

| Cause                                             | Prevalence (N) | Cumulative % |
|---------------------------------------------------|----------------|--------------|
| Oral disorders                                    | 229,285,300    | 12.05%       |
| Headache disorders                                | 202,888,300    | 22.71%       |
| Falls                                             | 134,934,500    | 29.80%       |
| Age-related and other hearing loss                |  99,869,870    | 35.05%       |
| Gynecological diseases                            |  96,264,690    | 40.11%       |
| Cirrhosis and other chronic liver diseases        |  75,951,740    | 44.10%       |
| Hemoglobinopathies and hemolytic anemias          |  75,041,930    | 48.04%       |
| Osteoarthritis                                    |  60,874,430    | 51.24%       |
| Low back pain                                     |  58,123,590    | 54.29%       |
| Upper digestive system diseases                   |  51,334,330    | 56.99%       |
| Sexually transmitted infections excl. HIV         |  51,264,400    | 59.69%       |
| Chronic kidney disease                            |  44,507,560    | 62.02%       |
| Anxiety disorders                                 |  38,671,010    | 64.06%       |
| Asthma                                            |  34,461,140    | 65.87%       |
| Diabetes mellitus                                 |  33,080,530    | 67.61%       |
| Gallbladder and biliary diseases                  |  31,350,140    | 69.25%       |
| Endocrine, metabolic, blood, and immune disorders |  28,594,150    | 70.76%       |
| Dietary iron deficiency                           |  27,339,070    | 72.19%       |
| Exposure to mechanical forces                     |  25,812,150    | 73.55%       |
| Tuberculosis                                      |  25,307,990    | 74.88%       |
| Other musculoskeletal disorders                   |  23,669,410    | 76.12%       |
| Chronic obstructive pulmonary disease             |  22,635,110    | 77.31%       |
| Depressive disorders                              |  21,634,370    | 78.45%       |
| Ischemic heart disease                            |  21,081,580    | 79.56%       |
| COVID-19                                          |  19,390,960    | 80.57%       |

##### die ultimative Pareto-Tabelle (ParetoMed)

alle 80%-Tabellen fusioniert:

| Cause                                             | Global DALYs | Global Prev. | WE DALYs | WE Prev.  |
|---------------------------------------------------|:------------:|:------------:|:--------:|:---------:|
| Anxiety disorders                                 |   63.57%     |   74.68%     |  31.61%  |  64.06%   |
| Asthma                                            |   75.45%     |   78.26%     |  67.86%  |  65.87%   |
| Chronic kidney disease                            |   59.90%     |   60.88%     |  48.28%  |  62.02%   |
| Diabetes mellitus                                 |   42.04%     |   70.53%     |  37.32%  |  67.61%   |
| Falls                                             |   61.76%     |   52.79%     |  11.94%  |  29.80%   |
| Headache disorders                                |   54.03%     |   19.02%     |  42.41%  |  22.71%   |
| Low back pain                                     |   45.02%     |   68.92%     |  16.52%  |  54.29%   |
| Oral disorders                                    |   73.57%     |   10.73%     |  61.21%  |  12.05%   |
| Osteoarthritis                                    |   76.36%     |   67.09%     |  53.09%  |  51.24%   |
| Age-related and other hearing loss                |      —       |   35.81%     |  46.58%  |  35.05%   |
| COVID-19                                          |    9.02%     |      —       |  63.59%  |  80.57%   |
| Chronic obstructive pulmonary disease             |   38.68%     |      —       |  34.48%  |  77.31%   |
| Cirrhosis and other chronic liver diseases        |      —       |   40.65%     |  58.60%  |  44.10%   |
| Depressive disorders                              |   47.42%     |      —       |  40.08%  |  78.45%   |
| Dietary iron deficiency                           |   68.08%     |   49.26%     |    —     |  72.19%   |
| Endocrine, metabolic, blood, and immune disorders |      —       |   73.33%     |  69.83%  |  70.76%   |
| Gynecological diseases                            |      —       |   45.18%     |  55.88%  |  40.11%   |
| Ischemic heart disease                            |   17.03%     |      —       |   6.62%  |  79.56%   |
| Other musculoskeletal disorders                   |      —       |   71.98%     |  51.52%  |  76.12%   |
| Tuberculosis                                      |   56.03%     |   30.92%     |    —     |  74.88%   |
| Alcohol use disorders                             |   78.83%     |      —       |  66.83%  |    —      |
| Blindness and vision loss                         |   69.32%     |   63.12%     |    —     |    —      |
| Breast cancer                                     |   77.24%     |      —       |  49.94%  |    —      |
| Colon and rectum cancer                           |   72.59%     |      —       |  44.61%  |    —      |
| Congenital birth defects                          |   51.99%     |      —       |  78.71%  |    —      |
| Gallbladder and biliary diseases                  |      —       |      —       |  79.39%  |  69.25%   |
| Hemoglobinopathies and hemolytic anemias          |      —       |   25.47%     |    —     |  48.04%   |
| Hypertensive heart disease                        |   71.55%     |      —       |  70.79%  |    —      |
| Lower respiratory infections                      |   35.29%     |      —       |  59.91%  |    —      |
| Neck pain                                         |   78.11%     |      —       |  62.42%  |    —      |
| Neonatal disorders                                |   24.95%     |      —       |  73.54%  |    —      |
| Self-harm                                         |   66.71%     |      —       |  57.26%  |    —      |
| Sexually transmitted infections excl. HIV         |      —       |   55.96%     |    —     |  59.69%   |
| Stomach cancer                                    |   74.54%     |      —       |  75.97%  |    —      |
| Stroke                                            |   31.78%     |      —       |  24.46%  |    —      |
| Tracheal, bronchus, and lung cancer               |   58.01%     |      —       |  28.38%  |    —      |
| Upper digestive system diseases                   |      —       |   58.50%     |    —     |  56.99%   |
| Alzheimer's disease and other dementias           |      —       |      —       |  20.50%  |    —      |
| Atrial fibrillation and flutter                   |      —       |      —       |  65.78%  |    —      |
| Brain and central nervous system cancer           |      —       |      —       |  76.68%  |    —      |
| Dermatitis                                        |      —       |   77.22%     |    —     |    —      |
| Drowning                                          |   79.50%     |      —       |    —     |    —      |
| Drug use disorders                                |      —       |      —       |  72.64%  |    —      |
| Environmental heat and cold exposure              |      —       |      —       |  71.73%  |    —      |
| Exposure to mechanical forces                     |      —       |      —       |    —     |  73.55%   |
| Fungal skin diseases                              |      —       |   79.27%     |    —     |    —      |
| HIV/AIDS                                          |   65.28%     |      —       |    —     |    —      |
| Interpersonal violence                            |   70.47%     |      —       |    —     |    —      |
| Intestinal nematode infections                    |      —       |   65.26%     |    —     |    —      |
| Leukemia                                          |      —       |      —       |  80.05%  |    —      |
| Liver cancer                                      |      —       |      —       |  78.04%  |    —      |
| Malaria                                           |   49.77%     |      —       |    —     |    —      |
| Other cardiovascular and circulatory diseases     |      —       |      —       |  68.86%  |    —      |
| Other unintentional injuries                      |      —       |   80.27%     |    —     |    —      |
| Pancreatic cancer                                 |      —       |      —       |  54.49%  |    —      |
| Parkinson's disease                               |      —       |      —       |  75.20%  |    —      |
| Prostate cancer                                   |      —       |      —       |  64.69%  |    —      |
| Road injuries                                     |      —       |      —       |  74.43%  |    —      |
| Schizophrenia                                     |      —       |      —       |  77.36%  |    —      |
| Vitamin A deficiency                              |      —       |   75.98%     |    —     |    —      |

### NEURO

- "Neurologie" (KOMPLETT)
- "Psychiatrie" (Theorie zum Fach & die wichtigsten Krankheitsbilder)
- "Psychosomatik" (Theorien/Konzepte + wichtigste Krankheitsbilder)

### SKILLS

- s. #biosync/Lernpläne/Curriculum_anthropologicum/SKILLS 

<hr style="border: none; height: 1px; border-bottom: 1px solid; border-image-slice: 1; border-width: 3px; border-image-source: linear-gradient(to right, transparent, lightsalmon, transparent); margin-top: 20px; margin-bottom: 20px; ">

parent: Lernpläne  
tags: 