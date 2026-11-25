# django-utils

Reusable Django utilities shared across projects: model and admin mixins, form fields, helpers, Django REST
framework building blocks, and a small framework to reserve features to some users ("gated features").

Everything here is project-agnostic. Project-specific behaviour is plugged in through hooks (methods to override,
settings, overridable templates), never through imports of the project.

## Installation

```bash
uv add "django-utils @ git+https://github.com/Krozark/django-utils.git@26.11.09"
```

Versions are calendar-based (`YY.MM.DD`) and tagged.

Optional features come with extras, for instance
`uv add "django-utils[drf,crypto] @ git+https://github.com/Krozark/django-utils.git"`:

| Extra | For |
|---|---|
| `drf` | the REST framework helpers (`django_utils.api`) |
| `private-storage` | `django_utils.api.private_storage` (also needs DRF) |
| `crypto` | `django_utils.rsa_keys` |
| `testing` | `django_utils.testing` (factory-boy and freezegun; its `api` part and the DRF test client also need `drf`) |

Then add it to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    ...,
    "django_utils",
]
```

Compatible with Django 5.2+ and 6.x, Python 3.12+.

## Layout

```
src/django_utils/
├── models/          # mixins.py (UUID, dates, created by, public, version, storage, soft deletion, registry,
│                    #            permission cache) and subscription.py (AbstractSubscriptionPlan)
├── admin.py         # admin mixins
├── forms/fields.py  # FileSizeField
├── utils.py         # helpers
├── rsa_keys.py      # (extra "crypto") RSA key pairs from the environment, generated in development
├── management/      # base.py: DryRunCommand, CleanupCommand
├── gating/          # registry, system checks, ExtraPermissionsBackend
├── templatetags/    # django_utils_gating ({% gated_block %}), django_utils_tags (language_flag), django_utils_forms (fluid forms)
├── templates/       # default templates, all under django_utils/
├── api/             # (extra "drf") permissions, serializers, envelope, renderers, handlers,
│                    # pagination, filters, views, private_storage
└── testing/         # (extra "testing") test cases, sub-test helpers and "contract" test cases;
                     # testing/api needs the "drf" extra too
```

## Model mixins

`django_utils.models` provides abstract models and helpers:

| Name | Purpose |
|---|---|
| `UUIDMixin` | `uuid` field (not the primary key) |
| `TimeStampedMixin` | `created_at` / `updated_at`, newest first by default, `get_created_at_display()` |
| `CreatedByMixin` | `TimeStampedMixin` + `created_by` FK to the user model |
| `IsPublicMixin` | `is_public` flag + `manager_public` manager |
| `VersionFieldMixin` / `AutoVersionFieldMixin` | `version` counter, auto-incremented when a field changes |
| `StorageSizeMixin` | `storage_size` in bytes, refreshed on each save through `update_size()` |
| `SoftDeletionMixin` | soft delete with a grace period; `get_expired()` returns what can be hard-deleted |
| `ClassRegistryMixin` | self-registration of the concrete models inheriting from the class that holds the registry |
| `PermissionCacheMixin` | for user models: `clear_permission_cache()` after the permissions of a user changed |
| `AbstractSubscriptionPlan` | abstract plan with `groups` and `user_permissions`; `get_permissions()` feeds an `ExtraPermissionsBackend` (several concrete plan models can coexist) |

## Admin, forms and helpers

- `django_utils.admin`: `CreatedByAdminMixin` (users only see and edit their own objects, with a username filter),
  `IsPublicAdminMixin`, `ReadOnlyAdminMixin`. The username filter uses a template shipped with the app, so
  `django_utils` must be in `INSTALLED_APPS`.
- `django_utils.forms.FileSizeField` (`forms/fields.py`): accepts `100MB`, `1 GB`... and cleans to bytes.
- `django_utils.utils`: `md5_checksum`, `set_m2m`, `lookup_by_uuid`, `get_model_permission`, `is_safe_redirect_url`.
- `django_utils.management.base`: `DryRunCommand` (a `--dry-run` option, `self.dry_run`) and `CleanupCommand`
  (deletes the objects of `get_queryset()`, with `--dry-run` and a report).
- `django_utils.rsa_keys` (extra `crypto`): `load_rsa_key_pair()` reads a PEM key pair from environment variables;
  `ensure_dev_keys()` generates and stores the missing ones in `.env` for development.

## REST framework (`django_utils.api`, extra `drf`)

| Module | Content |
|---|---|
| `permissions` | `FullModelPermissions` (view permission required on GET), `AllowNone`, `IsSuperuser`, `CurrentUser`, `CurrentUserOrSuperuser`, `CurrentUserOrSuperuserOrReadOnly`, `CreatedByObjectPermission` |
| `serializers` | `UUIDMixinSerializer`, `CreatedByMixinSerializer`, `CreatedByAndUUIDMixinSerializer`, `RequestUserSerializerMixin` (`check_user`, `check_perm`) |
| `envelope`, `renderers`, `handlers` | standard response `{success, status_code, data, message, errors}`: `StandardJSONRenderer` and `custom_exception_handler`; `HTMXRenderer` returns HTML partials for `?format=htmx` |
| `pagination` | `StandardResultsSetPagination` (`{results, pagination}`) |
| `filters` | `UUIDInFilter` (comma-separated UUIDs) |
| `views` | `PrivateFileDownloaderMixin` (`download` action), `GatedFeaturesView` |
| `private_storage` | `PrivateStorageFileViewer`: serves the private file of an object through `django-private-storage` (extra `private-storage`) |

```python
REST_FRAMEWORK = {
    "DEFAULT_RENDERER_CLASSES": [
        "django_utils.api.renderers.StandardJSONRenderer",
        "django_utils.api.renderers.HTMXRenderer",
    ],
    "EXCEPTION_HANDLER": "django_utils.api.handlers.custom_exception_handler",
    "DEFAULT_PAGINATION_CLASS": "django_utils.api.pagination.StandardResultsSetPagination",
}
```

`HTMXRenderer` looks for `<app_label>/partials/<model>_<list|detail|form|action>_partial.html` and falls back to
`django_utils/htmx/default_partial.html`. Subclass it to change `partials_path`.

## Testing (`django_utils.testing`, extra `testing`)

A small framework to test Django code by *contract*: you declare what a model, field, manager, serializer,
filterset or viewset is expected to look like, and generic tests check it. Anything that exists but was not declared
fails too, so a contract has to be updated whenever the code changes.

```python
from django.db import models
from django_utils.testing import ModelContractTestCase


class ArticleContract(ModelContractTestCase):
    model = Article
    factory = ArticleFactory  # factory-boy, used to build (not save) the instance
    build_kwargs = {"title": "Hello"}

    expected_repr = "<Article: Hello>"
    expected_natural_key = None  # the model must not define natural_key
    expected_verbose_names = {"en": ("article", "articles")}
    expected_fields = {"id": models.BigAutoField, "title": models.CharField}
    expected_properties = {"upper_title": {"getter_method": "get_upper_title"}}
```

Base classes imported in a test module are skipped, while a class forgetting a required attribute fails.

A complete walkthrough, from the settings to a viewset contract, is in [docs/testing.md](docs/testing.md).

| Module | Content |
|---|---|
| `testing` | `TestCase` and `SimpleTestCase` (frozen time, media cleanup, DRF client, lazy `users`), the mixins `FrozenTimeMixin` and `MediaCleanupMixin`, `subtests_cases`, `with_fixtures`, `rollback_atomic` |
| `testing.factories` | factory-boy factories: `UserFactory` (`AUTH_USER_MODEL`), `IsPublicMixinFactory` and `CreatedByMixinFactory`, base factories of the models using `IsPublicMixin` and `CreatedByMixin` |
| `testing` (contracts) | `ModelContractTestCase`, `FieldContractTestCase`, `LookupContractTestCase`, `ManagerContractTestCase` |
| `testing.api` (extra `drf`) | `RequestBuilderMixin`, `QueryCountMixin`, `SerializerContractTestCase`, `FilterSetContractTestCase`, `ViewSetContractTestCase` |

- `TestCase.users` maps a key to `None` (anonymous), an instance, or a callable creating the user (typically a
  factory-boy call), resolved once per class: `users = {"anonymous": None, "admin": lambda: UserFactory(is_staff=True)}`.
- `FrozenTimeMixin`: set `frozen_time = "2012-01-14 03:21:34"` to freeze the clock for the class.
- `MediaCleanupMixin`: empties the filesystem storages of `storages_to_clear` (default `("default",)`) before and
  after the class and after each test. It refuses to touch a directory outside the system temporary directory, so
  point the storages to a temporary location in your test settings.
- `subtests_cases` runs a test once per case, each in its own sub-test and rolled-back transaction. A case is a
  list/tuple or `{"data": ..., "raises": ValueError, "message": "..."}`.
- `with_fixtures` calls `fixtures_<name>()` before `test_<name>()`. The contract test cases use it with a single
  hook, `create_fixtures()`, which fills `self.instances` (and may create the objects of `users`).

Expectations are plain dicts, for instance for a viewset (`ROOT_URLCONF` must route it):

```python
@override_settings(ROOT_URLCONF="myproject.urls")
class ArticleViewSetContract(ViewSetContractTestCase):
    viewset_class = ArticleViewSet
    url_basename = "article"
    action_url_kwargs = {"retrieve": {"pk": 1}}
    users = {"anonymous": None, "admin": lambda: UserFactory(is_staff=True)}

    expected_actions = ["list", "retrieve"]
    expected_permissions = [
        {"action": "list", "user": "anonymous", "allowed": False},
        {"action": "list", "user": "admin", "allowed": True},
        ...,
    ]
    expected_querysets = [{"user": "admin", "instances": [0, 1]}]
    expected_query_counts = [{"action": "list", "user": "admin", "query_params": {"page": "1"}, "count": 2}]

    def create_fixtures(self):
        self.instances = [ArticleFactory(pk=1), ArticleFactory(pk=2)]
```

`QueryCountMixin` detects N+1 queries: `self.assert_query_count(url, create)` requires a GET to run the same number
of queries with 2 then 3 objects (`create` adds one), 1 for a detail and 2 for a paginated list unless `expected` says
otherwise; `assert_query_counts({url: create})` runs several cases. In a viewset contract, add `"create": lambda test: ...`
to an `expected_query_counts` case to get the same check.

With `strict_coverage = True` (the default) the viewset contract also fails when an action x user permission, an
action filterset, a user queryset or the query count of a safe action is not declared.

## Fluid forms (`django_utils_forms`)

- `{% load django_utils_forms %}{% render_fluid_form form show_labels=True grid_columns=2 %}` renders the CSRF token and
  every field in a `.form-grid` (the number of columns is the CSS variable `--form-columns`); `{% fluid_form_field
  form.email %}` renders one field. `StarRatingWidget` (`django_utils.forms`) is detected, a captcha field (by its
  class name) gets `.form-row--captcha`.
- A form lists in `fluid_full_width = ("subject", "message")` the fields that take the whole row of a multi-column grid
  (`.form-row--full`).
- The templates (`django_utils/forms/form.html`, `field_*.html`) are overridable; the library ships no CSS: the project
  styles `.form-row`, `.form-label`, `.form-input`, `.form-grid`, `.star-rating-widget`...

## Gated features (`django_utils.gating`)

A gated feature is a Django permission reserved for some users (e.g. a subscription plan). Models declare theirs:

```python
class Ambience(models.Model):
    gated_features = ["my_app.set_on_start"]

    class Meta:
        permissions = [("set_on_start", "Can set the on_start of an ambience")]
```

- A system check (`django_utils.E001` to `E003`) rejects malformed, unknown or ambiguous entries.
- `get_user_gated_features(user)` returns `{"set_on_start": True/False}` (`GatedFeaturesView` serves it as JSON).
- `ExtraPermissionsBackend` is a `ModelBackend` with one hook, `get_extra_permissions(user)`, to grant permissions
  coming from elsewhere (a subscription for instance). Add the subclass to `AUTHENTICATION_BACKENDS`.
- `{% load django_utils_gating %}{% gated_block "set_on_start" %}...{% endgated_block %}` renders Alpine.js
  `x-if="permissions.set_on_start"` branches, with a locked message as fallback. Override
  `django_utils/gating/gated_block.html` to change the markup or the message.
- `GatedFieldsSerializerMixin` (extra `drf`): `gated_fields = {"on_start": "my_app.set_on_start"}` makes the serializer
  refuse non-empty values for these fields when the user lacks the permission.

## Customizing

- **Templates** live under `django_utils/`; override them from your own app. Put your app **before** `django_utils`
  in `INSTALLED_APPS`: Django uses the first template found.
- **Hooks**: `ExtraPermissionsBackend.get_extra_permissions()`, `HTMXRenderer.partials_path` /
  `action_suffixes`, `GatedFieldsSerializerMixin.gated_fields`, `StorageSizeMixin.update_size()`,
  `ClassRegistryMixin._registry_key()`.
- **System checks** `django_utils.E001` to `E003` validate the `gated_features` of your models.

## Development

```bash
uv sync --all-extras                                    # create the venv, install dev tools and extras
uv run python -m django test --settings=tests.settings   # run the tests
uv run ruff check . && uv run ruff format .              # lint and format
uv run pre-commit install                                # enable git hooks
uv build                                                 # build sdist and wheel
```

## Conventions

- KISS and DRY; use Django built-ins, avoid premature abstractions.
- Imports at the top of the file, grouped (stdlib, third-party, Django, local), with `__all__`.
- Line length: 120 characters (Ruff).
- Tests use Django's `unittest` (`django.test`), not pytest.

## License

[BSD 2-Clause](LICENSE)
