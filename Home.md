Welcome to the BazakAttack wiki!

This repo is the culmination of my undergraduate thesis for Stern College for Women. The entirety of the thesis (by link) will be uploaded soon for a more thorough explanation. 

Essentially, three methods were used to analyze the Pentateuch:
1.TF-IDF
2.Leitwort analysis (named here for R' Amnon Bazaak), a methodology used by ancient and modern biblical commentators
3.A combination - leitwort results filtered by relevance as determined by TF-IDF weights. 

Here's a quick guide to the results files located here:
CSV Files:
* enBazaakOutput.csv - The generated leitworts for each parsha in the English JPS translation, using the default leitwort parameters
* enBazaakOutput90.csv - The generated leitworts for each parsha in the English JPS translation, using a 90 word spacial limit for leitwort determining
* enBazaakTFIDFOutput.csv - The generated leitworts for each parsha in the English JPS translation, filtered by the TF-IDF weights; only leitworts in the tops 50% of weights are kept
* enTFIDFParshaResults.csv - The top 20 TF-IDF weighted words for each parsha in the English JPS translation
* hebBazaakOutput.csv - The generated leitworts for each parsha in the hebrew, using the default leitwort parameters
* hebBazaakOutput90.csv - The generated leitworts for each parsha in the hebrew, using a 90 word spacial limit for leitwort determining
* hebBazaakTFIDFOutput.csv - The generated leitworts for each parsha in the hebrew, filtered by the TF-IDF weights; only leitworts in the tops 50% of weights are kept
* hebTFIDFParshaResults.csv - The top 20 TF-IDF weighted words for each parsha in the hebrew text
* parshaResultsEngKoren.csv - The top 20 TF-IDF weighted words for each parsha in the Koren Publishers english translation
* strippedHebBazaakOutput.csv - The generated leitworts for each parsha in the stripped down Hebrew
* strippedHebTFIDFparshaResults.csv - The top 20 TF-IDF weighted terms for each parsha in the stripped down hebrew