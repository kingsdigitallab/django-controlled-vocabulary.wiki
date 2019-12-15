# On-off set up

```
# install poetry
sudo pip install "poetry<1"
#
cd django-controlled-vocabulary
# let poetry install virtual environment
poetry install
```

# Run django tests

```
cd django-controlled-vocabulary
poetry shell
cd tests
./manage.py test controlled_vocabulary
```

# Run django testing app

```
cd django-controlled-vocabulary
poetry shell
cd tests
./manage.py migrate
./manage.py vocab init
./manage.py runserver 0:8000
```

# Build package & Publish to Pypi

```
poetry version
poetry build
poetry publish
```
