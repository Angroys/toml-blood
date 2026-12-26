# toml-blood: a port of the Python library toml in Blood

toml-blood is an independent port of part of the Python library [toml](https://github.com/uiri/toml) 0.10.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: reading TOML files. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`loads` and `load`, with dates, inline tables and arrays of tables

**Limits:** No `dumps`, no other decoders. It follows the original where that differs from the TOML standard, such as refusing arrays with mixed types. Keys without quotes that have letters outside ASCII, special Unicode spaces, surrogates, and hexadecimal numbers over 64 bits are refused. Error messages have no position.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/toml-blood.git
cd toml-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("toml")
```

## Tests

4 tests in Blood, and 12878 cases with the same result as the original. The port refused 441 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read a project file of 39 lines | 0.521 | 0.0873 | 6.0 times faster |
| Read a lock file of 1,800 lines | 18.1 | 1.4 | 13 times faster |
| Read `a = 1` | 0.00839 | 0.00507 | 1.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can toml-blood replace the Python library toml?

Only for the part it covers: `loads` and `load`, with dates, inline tables and arrays of tables. No `dumps`, no other decoders. It follows the original where that differs from the TOML standard, such as refusing arrays with mixed types. Keys without quotes that have letters outside ASCII, special Unicode spaces, surrogates, and hexadecimal numbers over 64 bits are refused. Error messages have no position. For input it does not cover it stops with an error. You build it yourself, and importing toml still loads the original.

### Is toml-blood faster than toml?

In the main task (Read a project file of 39 lines) this project measured 0.521 ms for the original and 0.0873 ms for the Blood version, which is 6.0 times faster. No measured task was slower.

### Does toml-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
