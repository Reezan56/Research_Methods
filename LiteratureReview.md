# Literature Review – Group 05

**Unit:** MIT653 Research Methods | **Trimester 3, 2026**
**Topic:** Using mobile technology/robots to support users with disabilities – Smart wheelchairs
**Members:** Rijan Timilsina (S20250258) · Md Monir Hossain (S20250336) · Lokendra Deuja (S20250338) · Tanvir Ahmed (S20250177)

**Research question:** How can machine learning help smart wheelchairs learn and adapt to the movement behaviours and navigation preferences of users with physical disabilities?

**Hypothesis:** Wheelchairs that use machine learning can learn a user's movement patterns and navigation preferences, and so give more personalised mobility help and more independence.

---

## Table of Contents
1. [Keywords for the Literature Search](#1-keywords-for-the-literature-search)
2. [Literature Sources, Databases and Inclusion Criteria](#2-literature-sources-databases-and-inclusion-criteria)
3. [Summary of Key Insights from Each Paper](#3-summary-of-key-insights-from-each-paper)
4. [Analysis: Themes, Findings, Methods and Gaps](#4-analysis-themes-findings-methods-and-gaps)
5. [Outline of the Literature Review](#5-outline-of-the-literature-review)
6. [Introduction](#6-introduction)
7. [Purpose and Aims of the Literature Review](#7-purpose-and-aims-of-the-literature-review)
8. [Literature Review Process](#8-literature-review-process)
9. [Concept Matrix](#9-concept-matrix)
10. [Literature Map](#10-literature-map)
11. [References](#11-references)

---

## 1. Keywords for the Literature Search

| No. | Keyword / search term | Purpose |
|---|---|---|
| 1 | "smart wheelchair" | Find existing smart wheelchair systems |
| 2 | "smart wheelchair" AND "machine learning" | Find ML applications in wheelchairs |
| 3 | "adaptive wheelchair control" | Find personalised/adaptive assistance |
| 4 | "wheelchair user" AND "movement behaviour" | Understand how users drive and move |
| 5 | "powered wheelchair" AND "joystick input" | Joystick data as a sign of user behaviour |
| 6 | "wheelchair mobility" AND "smartphone sensors" | Mobile-based movement monitoring |
| 7 | "assistive technology" AND "artificial intelligence" | Smart assistive solutions |
| 8 | "human–wheelchair interaction" | How users and systems interact |
| 9 | "personalised mobility assistance" | Adjusting help to single users |
| 10 | "wheelchair assessment" AND "machine learning" | ML for wheelchair recommendation |
| 11 | "shared control" AND "wheelchair" | User and system sharing control |
| 12 | "learning by demonstration" AND "wheelchair" | Learning assistance from human demonstrations |
| 13 | "reinforcement learning" AND "wheelchair navigation" | RL for navigation and control |
| 14 | "driving motivation" AND "assistance" | Keeping the user engaged while assisted |
| 15 | "wheelchair" AND "user preference" | Learning individual navigation preferences |
| 16 | "user intention estimation" AND "wheelchair" | Predicting where the user wants to go |

Boolean operators (AND/OR) and quotation marks were used to narrow results.

---

## 2. Literature Sources, Databases and Inclusion Criteria

### Types of literature sources
- Peer-reviewed journal articles (e.g., *IEEE Transactions on Haptics*, *IEEE Transactions on Robotics*, *Sensors*, *Healthcare*)
- Peer-reviewed conference papers (e.g., ICORR, ICCV Workshops)
- Open peer-review articles (*Wellcome Open Research*)
- Recent preprints / review papers (arXiv) for the newest developments

### Academic databases used
- Google Scholar
- IEEE Xplore
- MDPI (Sensors, Healthcare, IJERPH)
- Taylor & Francis Online
- arXiv
- Wellcome Open Research / PubMed
- SciSpace (for finding and screening related papers)
- SIHE Library databases

### Inclusion criteria
- Published between **2016 and 2026** (recent work, plus key foundational studies)
- Written in **English**
- **Directly related** to smart/powered wheelchairs, assistive mobility, or machine learning for wheelchair users
- Peer-reviewed, or a well-cited preprint from a recognised research group
- Full text available through the databases above

### Exclusion criteria
- Papers not about wheelchairs or assistive mobility
- Opinion pieces, news articles and non-academic websites
- Papers without a clear method or results
- Duplicate versions of the same study

---

## 3. Summary of Key Insights from Each Paper

| Paper | Found by | Method | Key findings | Research gap | Contribution to our research question |
|---|---|---|---|---|---|
| [1] Carver et al. (2016) | Rijan | Study of mobility assistive devices and participation | Mobility devices should be judged by independence, participation and quality of life, not only movement | Does not consider intelligent or adaptive wheelchairs | Shows that personalised help must focus on each user's real needs |
| [2] Jayasekara et al. (2023) | Rijan | Built a smart wheelchair with robotics, AI, computer vision and a mobile app | Voice, gesture, Bluetooth and phone control improve accessibility; obstacle detection improves safety | Does not learn individual driving behaviour over time | Shows the technology base a learning wheelchair can build on |
| [3] Fu et al. (2021) | Rijan | Smartphone sensors (accelerometers) + machine learning | Everyday mobile devices can measure wheelchair movement | Focus on measuring, not on adjusting help | Shows movement data can be collected cheaply for ML |
| [4] Kim et al. (2023) | Tanvir | Literature review of smart wheelchair systems | Covers input methods (BCI, EMG, head, eye, voice), navigation and SLAM; shared control is a leading approach | Few commercial products; privacy, training and safety problems remain | Confirms that balancing autonomy and user control is the key need |
| [5] Gillham et al. (2018) | Tanvir | Analysis of joystick input features | Smoothness, tremor and steering style show each user's driving profile | Features not yet combined into a full adaptive system | Shows joystick data can identify individual driving behaviour |
| [6] Fang & Ping (2022) | Tanvir | Decision-tree (CART) machine learning on wheelchair assessment cases | Head condition, age, pelvic condition and cognitive ability are key factors | Used for selection, not for driving assistance | Shows ML can find which user features matter |
| [7] Kucukyilmaz & Demiris (2018) | Monir | Learning by demonstration (Gaussian process regression) | Wheelchair learns a user's preferred assistance from joystick, speed and sensor data | Small studies; long-term change in users not covered | Directly shows how a wheelchair can learn personal assistance style |
| [8] Xi & Shino (2020) | Monir | Reinforcement learning for shared control | Help is adjusted to physical ability and driving motivation | Mainly simulation; real-world safety needs more testing | Shows assistance can adapt without taking over |
| [9] Bähler et al. (2025) | Monir | Reinforcement learning, omnidirectional wheelchair, simulation-to-real | Smoother driving and fewer joystick corrections | Limited user testing | Shows RL can improve shared control |
| [10] Erdogan & Argall (2017) | Lokendra | Predicting preferred shared-control mode from effort, safety and performance | User preference can be predicted without constant feedback | Preference may change over time | Shows the wheelchair can learn *how much* help each user wants |
| [11] Chang et al. (2018) | Lokendra | Support vector machine ranks candidate paths from past user choices | Acts when confident, asks the user when unsure | Trained mainly in a simulator | Shows navigation preferences can be learned from past choices |
| [12] Estévez Casado et al. (2026) | Lokendra | Diffusion model using joystick, obstacles, gaze and head pose | Predicts several possible future paths and models uncertainty | High computation; needs more real-world tests | Shows how short-term user intention can be estimated safely |

---

## 4. Analysis: Themes, Findings, Methods and Gaps

### Common themes
1. **Mobility, independence and user needs** – [1], [4], [6]
2. **Smart wheelchair technology and intelligent navigation** – [2], [4], [9]
3. **Movement tracking and driving behaviour** – [3], [5], [12]
4. **Machine learning for personalised assistance** – [3], [5], [6], [7]–[12]
5. **Shared control and adaptive assistance** – [7]–[12]
6. **Preference learning and intention estimation** – [10], [11], [12]
7. **Safety and keeping the user in control** – [4], [7]–[12]

### Key findings
- Every user is different; one fixed setting does not suit everyone [1], [5], [6].
- Movement data from joysticks and phone sensors can describe how each person drives [3], [5].
- Machine learning can learn assistance from demonstration [7], from feedback (RL) [8], [9], and from past choices [10], [11].
- Newer work models uncertainty and asks the user when unsure [11], [12].

### Methodologies used
Literature review [4]; prototype development [2]; sensor data + ML [3]; feature analysis [5]; decision trees [6]; Gaussian process regression [7]; reinforcement learning [8], [9]; preference prediction [10]; support vector machines [11]; diffusion models [12].

### Research gaps and unresolved issues
- Movement tracking, preference learning and intention estimation are mostly studied **separately**.
- Few systems learn from the user **continuously over time** as their abilities change.
- Many studies are **simulation-based** or have small numbers of participants.
- **Safety**, privacy and data reliability are still open problems.

### How the papers help answer our research question
Papers [3] and [5] show *what data* to learn from. Papers [6]–[12] show *which ML methods* can learn user behaviour. Papers [1] and [4] show *why* personalisation and user control matter. Together they point to a wheelchair that combines long-term preference learning with short-term intention estimation.

---

## 5. Outline of the Literature Review

1. Introduction – background on smart wheelchairs and the problem
2. Purpose and aims of the review
3. Literature review process – research question, keywords, databases, criteria
4. Concept matrix – papers vs themes
5. Literature map – how themes connect
6. Main body – discussion by theme
   - Mobility and user needs
   - Smart wheelchair technology
   - Movement tracking and behaviour
   - Machine learning and personalisation
   - Shared control, learning by demonstration and RL
   - Preference and intention prediction
   - Research gaps
7. Summary of findings
8. Conclusion
9. References

---

## 6. Introduction

Mobile technology, robotics and artificial intelligence create new ways to improve the independence of people with physical disabilities. Standard powered wheelchairs are driven with a joystick, but people with tremor, muscle weakness or limited upper-body movement can find this hard to do safely. Mobility devices matter not only for movement but also for participation and quality of life [1]. Recent smart wheelchairs add obstacle detection, voice and gesture control and phone apps [2], [4], and smartphone sensors can track how users move [3]. Joystick data can reveal each person's driving style [5], and machine learning can identify the user factors that matter in wheelchair assessment [6]. Further studies have used learning by demonstration [7], reinforcement learning [8], [9], preference prediction [10], [11] and intention estimation [12] to adapt the help a wheelchair gives. This review explores how machine learning can help smart wheelchairs learn and adapt to each user's movement behaviour.

---

## 7. Purpose and Aims of the Literature Review

**Purpose:** To review current research on smart wheelchairs and machine learning, and to find out how wheelchairs can learn each user's movement behaviour and navigation preferences.

**Aims:**
1. Examine current smart wheelchair technology – navigation, obstacle detection, voice, gesture and mobile control [2], [4].
2. Study how user movement is monitored – smartphone sensors and joystick inputs [3], [5].
3. Review machine learning methods for personalised assistance [3]–[12].
4. Understand shared control and adaptive assistance [7]–[12].
5. Assess how differences between users affect wheelchair support [1], [5], [6], [10]–[12].
6. Identify research gaps and opportunities for a wheelchair that learns over time.

---

## 8. Literature Review Process

1. **Research question and hypothesis** defined (see top of this file).
2. **Keywords** chosen (Section 1) and combined with Boolean operators.
3. **Databases searched** – Google Scholar, IEEE Xplore, MDPI, arXiv, Wellcome Open Research, SIHE Library (Section 2).
4. **Screening** – titles and abstracts checked against the inclusion/exclusion criteria.
5. **Selection** – each member chose 3 papers (12 in total).
6. **Analysis** – each paper summarised (Section 3), themes compared in a concept matrix (Section 9) and linked in a literature map (Section 10).

**Topic evaluation:** Good. The topic is current and researchable. Challenges include collecting enough movement data, differences between users, safety risks from wrong predictions, and the need for special equipment for testing.

---

## 9. Concept Matrix

| Theme | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] | [10] | [11] | [12] |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mobility, independence & user needs | ✓ | ✓ | ✓ | ✓ |  | ✓ |  | ✓ |  |  |  |  |
| Smart wheelchair tech & navigation |  | ✓ |  | ✓ |  |  |  |  | ✓ |  | ✓ | ✓ |
| Movement tracking (sensors/joystick) |  |  | ✓ |  | ✓ |  | ✓ |  |  |  |  | ✓ |
| Machine learning |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Personalised assistance | ✓ |  |  | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✓ |  |
| Shared control |  |  |  | ✓ | ✓ |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Reinforcement learning |  |  |  | ✓ |  |  |  | ✓ | ✓ |  |  |  |
| Preference / intention prediction |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ |
| Safety & user control |  | ✓ |  | ✓ |  |  | ✓ | ✓ | ✓ | ✓ |  | ✓ |

---

## 10. Literature Map

```mermaid
flowchart TD
    RQ["Research question:<br/>How can ML help smart wheelchairs<br/>learn users' movement behaviour?"]

    A["1. Mobility, independence & user needs<br/>[1], [4], [6]"]
    B["2. Smart wheelchair technology<br/>[2], [4]"]
    C["3. Movement tracking & behaviour<br/>[3], [5]"]
    D["4. ML & personalised assistance<br/>[6], [7]"]
    E["5. Shared control & adaptive control (RL)<br/>[7], [8], [9]"]
    F["6. Preference & intention prediction<br/>[10], [11], [12]"]
    G["Research gap:<br/>combine long-term preference learning<br/>with short-term intention estimation,<br/>keeping safety and user control"]

    RQ --> A
    RQ --> B
    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

---

## 11. References

1. Carver, J., Ganus, A., Ivey, J. M., Plummer, T., & Eubank, A. (2016). The impact of mobility assistive technology devices on participation for individuals with disabilities. *Disability and Rehabilitation: Assistive Technology, 11*(6), 468–477. https://doi.org/10.3109/17483107.2015.1027295
2. Jayasekara, N., Kulathunge, B., Premaratne, H., Nilam, I., Rajapaksha, S., & Krishara, J. (2023). Revolutionizing accessibility: Smart wheelchair robot and mobile application for mobility, assistance, and home management. *Journal of Robotics and Control (JRC), 5*(1), 27–53.
3. Fu, J., Zhang, S., Wang, H., Zhao, Y. D., & Qian, G. (2021). A novel mobile device-based approach to quantitative mobility measurements for power wheelchair users. *Sensors, 21*(24), 8275. https://doi.org/10.3390/s21248275
4. Kim, Y., Velamala, B., Choi, Y., Kim, Y., Kim, H., Kulkarni, N., & Lee, E.-J. (2023). A literature review on the smart wheelchair systems. *arXiv:2312.01285*. https://arxiv.org/abs/2312.01285
5. Gillham, M., Pepper, M., Kelly, S., & Howells, G. (2018). Feature determination from powered wheelchair user joystick input characteristics for adapting driving assistance. *Wellcome Open Research, 2*, 93. https://doi.org/10.12688/wellcomeopenres.12280.3
6. Fang, K.-T., & Ping, C.-H. (2022). Using machine learning to explore the crucial factors of assistive technology assessments: Cases of wheelchairs. *Healthcare, 10*(11), 2238. https://doi.org/10.3390/healthcare10112238
7. Kucukyilmaz, A., & Demiris, Y. (2018). Learning shared control by demonstration for personalized wheelchair assistance. *IEEE Transactions on Haptics, 11*(3), 431–442. https://doi.org/10.1109/TOH.2018.2804911
8. Xi, L., & Shino, M. (2020). Shared control of an electric wheelchair considering physical functions and driving motivation. *International Journal of Environmental Research and Public Health, 17*(15), 5502. https://doi.org/10.3390/ijerph17155502
9. Bähler, J., Paez-Granados, D., & Peña-Queralta, J. (2025). Shared control of holonomic wheelchairs through reinforcement learning. *arXiv:2507.17055*.
10. Erdogan, A., & Argall, B. D. (2017). Prediction of user preference over shared-control paradigms for a robotic wheelchair. In *2017 International Conference on Rehabilitation Robotics (ICORR)* (pp. 1106–1111). https://doi.org/10.1109/ICORR.2017.8009397
11. Chang, Y., Kutbi, M., Agadakos, N., Sun, B., & Mordohai, P. (2018). A shared autonomy approach for wheelchair navigation based on learned user preferences. In *Proceedings of the IEEE International Conference on Computer Vision Workshops* (pp. 1490–1499). https://doi.org/10.1109/ICCVW.2017.176
12. Estévez Casado, F., Chacón Quesada, R., & Demiris, Y. (2026). Navigating uncertainty: Diffusion-based user intention estimation for wheelchair assistance. *IEEE Transactions on Robotics, 42*, 80–97. https://doi.org/10.1109/TRO.2025.3637101
