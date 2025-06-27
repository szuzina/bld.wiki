By forking the repository, everybody can make adjustments, in addition to the fine-tuning possibilities in the notebook. 

```mermaid
graph TD
  bld --> bld_inner
  bld_inner --> data
  data --> init1[init.py]
  data --> datadownloader.py
  data --> dataloader.py
  bld_inner --> evaluation
  evaluation --> init2[init.py]
  evaluation --> analysis.py
  evaluation --> metricsevaluator.py
  evaluation --> traditionalmetrics.py
  bld_inner --> metrics
  metrics --> init3[init.py]
  metrics --> bldcalculator.py
  metrics --> distancecalculator.py
  metrics --> evaluationmetrics.py
  metrics --> msicalculator.py
  bld_inner --> utils
  utils --> init4[init.py]
  utils --> formatter.py
  utils --> splitmask.py
  bld_inner --> init5[init.py]
  bld --> .gitignore
  bld --> README.md
  bld --> main.py
  bld --> requirements.txt
```