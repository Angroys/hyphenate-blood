# hyphenate-blood: a port of the Python library hyphenate in Blood

hyphenate-blood is an independent port of part of the Python library [hyphenate](https://github.com/jfinkels/hyphenate) 1.1.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: hyphenation of English words. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/nlp.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`hyphenate_word` with the English patterns and exceptions, and `Hyphenator` for your own

**Limits:** Patterns of your own can only have the letters a to z, dots and digits, and exceptions only a to z and hyphens.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/hyphenate-blood.git
cd hyphenate-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("hyphenate")
```

## Tests

3 tests in Blood, and 2628 cases with the same result as the original. The port refused 4 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Hyphenate 500 words | 8.11 | 1.95 | 4.2 times faster |
| Hyphenate 17 long words | 0.358 | 0.0639 | 5.6 times faster |
| Load the English patterns | 19.5 | 1.19 | 16 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can hyphenate-blood replace the Python library hyphenate?

Only for the part it covers: `hyphenate_word` with the English patterns and exceptions, and `Hyphenator` for your own. Patterns of your own can only have the letters a to z, dots and digits, and exceptions only a to z and hyphens. For input it does not cover it stops with an error. You build it yourself, and importing hyphenate still loads the original.

### Is hyphenate-blood faster than hyphenate?

In the main task (Hyphenate 500 words) this project measured 8.11 ms for the original and 1.95 ms for the Blood version, which is 4.2 times faster. No measured task was slower.

### Does hyphenate-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Public domain, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
