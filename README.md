# DSS4NAFA workshop

Try DSS4NAFA. Help us improve it.

Scan this code to open this repository on your phone:

<img src="qr-code.svg" alt="QR code for https://github.com/franckalbinet/dss4nafa-workshop" width="200">

Or type this address: [tinyurl.com/dss4nafa-workshop](https://tinyurl.com/dss4nafa-workshop)

DSS4NAFA is the Decision Support System for Nuclear Emergencies Affecting Food and Agriculture. This workshop is on Wednesday 9 December 2026, in Futaba, Fukushima. It is part of Theme 2, "Tools and Strategies for Monitoring and Remediation in Agriculture During Radiological Emergencies", of the International Symposium on Monitoring and Remediation of Radioactive Contamination in Food and Agriculture.

## Survey

Please fill in our [short survey](https://forms.gle/dD6XWBb8Fn6f5PF98). It is anonymous, and every question is optional. It asks about decisions in five fictional situations, about the software and about data. You can answer it even if you do not come to the workshop.

To read the questions slowly or to translate them first, use the copy in [survey.md](survey.md).

## Who the workshop is for

- **Responders**: decision makers, sample collectors, laboratories and their institutions. They respond to nuclear emergencies that affect food, agriculture and soils, and they remediate farmland afterwards.
- **Member States** that want to try DSS4NAFA, help improve it or adapt it to their needs.
- **Researchers** who want to work with us.

## Agenda

The first half has presentations and demos. The second half has questions and practice.

| # | Session | Speakers | Minutes |
|---|---|---|---|
| 1 | [DSS4NAFA added value](01-added-value/) | Lazar Adjigogov | 30 |
| 2 | [DSS4NAFA decision making](02-decision-making/) | Franck Albinet | 30 |
| 3 | [OREFA: optimizing decision making](03-orefa/) | Floris Abrams | 30 |
| 4 | Break | | 30 |
| 5 | Questions and answers | Lazar, Franck, Floris | 15 |
| 6 | Practice exercises | Lazar, Franck, Floris | 60 |
| 7 | Wrap-up, questions and answers | Lazar, Franck, Floris | 15 |

The day before, on Tuesday 8 December, Franck Albinet presents DSS4NAFA at the symposium. The slides and their links are in [00-symposium-talk](00-symposium-talk/).

## Before the workshop

1. Watch the [DSS4NAFA video](https://www.youtube.com/watch?v=Ut4GzjKabMc) (3.5 minutes).
2. Bring a laptop or a tablet. In the practice, you use the [DSS4NAFA demo instance](https://dss4nafa.edusoft.mk:3000/). We give you the login and password at the workshop.
3. If you have time, read Chapter 3 of the [DSS4NAFA book](https://openknowledge.fao.org/3/ca6666en/CA6666EN.pdf).

## Take part

- **Survey**: fill in the [survey](https://forms.gle/dD6XWBb8Fn6f5PF98).
- **During the workshop**: tell us what you think, in the sessions or in the breaks.
- **After the workshop**: write to Franck Albinet at [dss4nafa.gurgle499@passinbox.com](mailto:dss4nafa.gurgle499@passinbox.com), or [open an issue](https://github.com/franckalbinet/dss4nafa-workshop/issues/new) in this repository.
- **Member States and institutions**: to discuss using DSS4NAFA in your country, contact Gerd Dercon. He works at the Soil and Water Management and Crop Nutrition Laboratory (SWMCNL) of the Joint FAO/IAEA Centre of Nuclear Techniques in Food and Agriculture, at the IAEA Laboratories in Seibersdorf, Austria.

## DSS4NAFA in brief

DSS4NAFA links field sampling, laboratories and decision makers in one system. It helps in an emergency and during remediation.

DSS4NAFA does not make decisions. For each administrative unit, it suggests to restrict, not to restrict or to collect more samples. Officials accept or reject each suggestion.

[about-dss4nafa.md](about-dss4nafa.md) describes the problem that DSS4NAFA solves, its modules, its design and its history.

## The three steps of a response

The workshop follows the steps of a response. Each session covers one step:

- **Sampling and data collection** (session 1): DSS4NAFA plans the samples, guides the field teams and collects the laboratory results.
- **Decision making** (session 2): the DSS4NAFA dashboards turn the results into suggested restrictions.
- **Remediation** (session 3): OREFA plans where, how and when to clean up contaminated farmland.

## Repository layout

    00-symposium-talk/     the symposium talk of 8 December, with its links
    01-added-value/        session 1: from sampling plan to laboratory results
    02-decision-making/    session 2: restriction decisions
      dashboards/          step-by-step screenshots of the hotspots, logmap and restriction dashboards (PDF)
    03-orefa/              session 3: remediation of contaminated farmland
    data/                  example input files for DSS4NAFA
    research/              our ongoing research: open questions and dilemmas
    about-dss4nafa.md      the problem DSS4NAFA solves, its modules, design and history
    qr-code.svg            QR code that links to this repository
    survey.md              a copy of the survey

## Our ongoing research

We continue to improve how DSS4NAFA plans sampling and remediation. [research/open-questions.md](research/open-questions.md) lists the questions that we work on. [research/dilemmas.md](research/dilemmas.md) lists the trade-offs behind them. If you want to work on them with us, write to [dss4nafa.gurgle499@passinbox.com](mailto:dss4nafa.gurgle499@passinbox.com).

## References

- Abrams, F. (2023). Towards more effective spatio-temporal schemes for remediation of agricultural soils in response to large-scale contamination with radionuclides. PhD thesis, KU Leuven and SCK CEN. [Lirias](https://lirias.kuleuven.be/handle/20.500.12942/730653).
- Lee Zhi Yi, A. and Dercon, G. (2019). Data management and visualisation in response to large-scale nuclear emergencies affecting food and agriculture. Rome: FAO/IAEA. [PDF](https://openknowledge.fao.org/3/ca6666en/CA6666EN.pdf).
- [Joint FAO/IAEA Centre of Nuclear Techniques in Food and Agriculture](https://www.fao.org/agriculture/fao-iaea-nuclear-techniques/en).

## Contributors

Lazar Adjigogov, Franck Albinet and Floris Abrams.

## Licence

The materials in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
