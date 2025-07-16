Additional hints for using the nnUNet framework.

These thoughts are incorporated in our code, but may still be helpful for troubleshooting or other application.

* The proper dataset format requirements are available [here](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md).
* When using multiple datasets, the datasets should be in the `nnUNet_raw` folder. For example `Dataset001_Prsotate` and `Dataset002_Brain`. Under `Dataset001_Prostate` will be the `imagesTr`, `imagesTs`, `labelsTr` folders. 
* When creating `dataset.json`, `channel_names`, `labels`, `numTraining` and `file_ending` are mandatory. If there are more than one labelled object (i.e. there is backgound 0 and label 1 and label 2), do not forget to define all the labels in `channel_names`.

Using Linux terminal for training:
* every time opening the terminal, the declaration of the environmental variables is needed.
`export nnUNet_raw="..."`
`export nnUNet_preprocessed="..."`
`export nnUNet_results="..."`
* the package requirements, as well as `nnunetv2` needs to be installed to the `venv` (it can be created manually using terminal).


