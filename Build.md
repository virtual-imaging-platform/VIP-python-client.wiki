
1. Clone the repo in an empty dir to avoid buiding test / unwanted things on pypi

2. 

```
hatch build
twine upload -r testpypi dist/*
twine upload -r pypi dist/*
```