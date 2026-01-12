# The 2xd-config.json File

**The 2xd-config.json File is mandatory for running projects based on the 2XD2-Engine. It contains essential
configuration settings that dictate how the engine operates within your project.**

## Location

The `2xd-config.json` file should be placed in the working directory of your project, typically the root directory where
your executable is located.

## Structure
The `2xd-config.json` file is structured in JSON format and includes various configuration options. Below is an example

of a typical `2xd-config.json` file:

```json
{
  "engine-resources": "path/to/2xd2/resources/",
  "option-1" : "value-1"
}
```

## Mandatory Fields

- **engine-resources**: This field specifies the path to the 2XD2 engine resources. It is crucial for the engine to
  locate its assets and configurations. Ensure that the path is correct relative to your project's working directory.

## Additional Configuration Options
- **default-font**: Specifies the default font to be used by the engine.

