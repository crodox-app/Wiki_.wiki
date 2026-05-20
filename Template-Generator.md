# Template Generator

The Crodox Template Generator is a Python script that produces starter Crodox grammar definitions for supported programming languages.

## Usage

```bash
python crodox_template_generator.py <language>
python crodox_template_generator.py <language> --output <file>
```

### Examples

```bash
# Print Python definition to stdout
python crodox_template_generator.py python

# Write to a file
python crodox_template_generator.py python --output python.crodox
```

## Supported Languages

| Language | Command |
|----------|---------|
| Python | `python crodox_template_generator.py python` |

## Adding New Languages

To add a new language, edit `crodox_template_generator.py`:

1. Create a new generator function:
   ```python
   def generate_mylang() -> str:
       lines = [
           '<~"FROM".ext~>',
           '    # ... your objects here ...',
           '<~>',
       ]
       return '\n'.join(lines) + '\n'
   ```

2. Register it in the `LANGUAGES` dictionary:
   ```python
   LANGUAGES: dict[str, Callable[[], str]] = {
       "python": generate_python,
       "mylang": generate_mylang,
   }
   ```

3. Run it:
   ```bash
   python crodox_template_generator.py mylang
   ```

## Download

The generator script is included in this wiki repository: [`crodox_template_generator.py`](https://crodox-software-gmbh.ghe.com/crodox/Wiki/blob/master/crodox_template_generator.py)
