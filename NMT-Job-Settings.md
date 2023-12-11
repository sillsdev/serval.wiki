The default settings are all here: https://github.com/sillsdev/machine.py/blob/main/machine/jobs/settings.yaml

There are 3 sets of environments in Serval:
* Production
* Staging
* Development

These are set by the environment variable `ASPNETCORE_ENVIRONMENT` and control how the default settings for machine.py and also for Serval and Machine both work.

An example JSON file to override machine.py settings looks like the following:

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