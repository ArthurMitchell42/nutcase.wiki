#### **From V0.2.0 (Currently in beta)**

## Location
The configuration file should be placed in the directory that is mapped to _/config_ in the docker-compose or command line used to run NUTCase. To be found and used the configuration file should have the file name _nutcase.yml_.

## Format 
The format is YAML and consists of named sections that perform dedicated function.

**For versions up to V0.2.0 the only valid section name is rework** and it is used to specify the rework on the variables, see [Reworking variables](https://github.com/ArthurMitchell42/nutcase/wiki/Reworking-variables-using-the-configuration-file)

The file should have a list of the rework operations in a section labelled _rework_. Each rework directive has a number of fields that control which variables from the UPS are used what happens to make a new variable.

```yaml
rework:
  - from: .....
    to: .....
    style: .....
    control: .....
  - from: .....
    to: .....
    style: .....
    control: .....
```

Details of what reworking options are available are listed in [Reworking variables](https://github.com/ArthurMitchell42/nutcase/wiki/Reworking-variables-using-the-configuration-file)

**From versions > V0.2.0 only**
## Valid sections

| Section name | Purpose |
| ------------ | ------- |
| rework | Sets a sequence of rules to generate new variables in the JSON output based on rework rules |
| webhooks | Defines a set of URLs which will be called under given conditions [See WebHooks](https://github.com/ArthurMitchell42/nutcase/wiki/WebHooks) for details |
| settings | General settings which override the environment variables |

## The webhooks Section

## The settings Section

