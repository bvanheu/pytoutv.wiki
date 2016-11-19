1. Bump the version number as needed in `toutv/__init__.py`.
2. Create a [source distribution](https://packaging.python.org/distributing/#source-distributions) tarball with `python3 setup.py sdist`.
3. Create a [pure wheel](https://packaging.python.org/distributing/#pure-python-wheels) with `python3 setup.py bdist_wheel`.
4. Upload to Pypi with `twine upload dist/*`.