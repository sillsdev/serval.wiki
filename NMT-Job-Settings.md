The default settings are all here: https://github.com/sillsdev/machine.py/blob/main/machine/jobs/settings.yaml


Some potential settings to put into the JSON are:

``` json
{
  "max_steps": 20000,
  "huggingface": {
      "parent_model_name": "facebook/nllb-200-distilled-1.3B",
      "train_params": {
         "per_device_train_batch_size": 4
    }
  }
}
```