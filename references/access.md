# Access Control & Permissions

Drupal layers access control across several mechanisms — choose by scope:

| Scope | Mechanism |
|-------|-----------|
| Route | `requirements:` in `*.routing.yml` (`_permission`, `_role`, `_entity_access`, `_custom_access`) |
| Entity (per-row) | Entity access handler + `hook_entity_access` |
| Field | `hook_entity_field_access` |
| Custom checkpoints | Inject `current_user`, return `AccessResult::*` |

All access checks return an `AccessResultInterface` with cacheability metadata. **Cacheability is mandatory** — without it the result is uncacheable and dynamic page cache misses.

See `routing-system.md` for route definitions and `entity-api.md` for `accessCheck(TRUE)` on queries.

## Defining Permissions

### Static Permissions

`my_module.permissions.yml`:

```yaml
administer my_module:
  title: 'Administer My Module'
  description: 'Configure module settings and manage all entries.'
  restrict access: true

view internal notes:
  title: 'View internal notes'
  description: 'See notes intended for staff only.'

create my_module entries:
  title: 'Create My Module entries'
```

`restrict access: true` adds a security warning in the admin UI for permissions that grant elevated trust.

### Dynamic Permissions

When permissions depend on runtime data (e.g. one per bundle), declare a callable:

```yaml
permission_callbacks:
  - Drupal\my_module\MyModulePermissions::permissions
```

```php
namespace Drupal\my_module;

use Drupal\Core\DependencyInjection\ContainerInjectionInterface;
use Drupal\Core\Entity\EntityTypeManagerInterface;
use Drupal\Core\StringTranslation\StringTranslationTrait;
use Symfony\Component\DependencyInjection\ContainerInterface;

class MyModulePermissions implements ContainerInjectionInterface {

  use StringTranslationTrait;

  public function __construct(
    protected EntityTypeManagerInterface $entityTypeManager,
  ) {}

  public static function create(ContainerInterface $container): static {
    return new static($container->get('entity_type.manager'));
  }

  public function permissions(): array {
    $permissions = [];

    $bundles = $this->entityTypeManager
      ->getStorage('node_type')
      ->loadMultiple();

    foreach ($bundles as $bundle) {
      $permissions["edit any {$bundle->id()} via my_module"] = [
        'title' => $this->t('Edit any %bundle via My Module', ['%bundle' => $bundle->label()]),
      ];
    }

    return $permissions;
  }

}
```

## Route Access

### `_permission` — Single or Multiple Permissions

```yaml
my_module.admin:
  path: '/admin/my-module'
  defaults:
    _controller: '\Drupal\my_module\Controller\AdminController::overview'
  requirements:
    _permission: 'administer my_module'

my_module.view:
  path: '/my-module/view'
  defaults:
    _controller: '\Drupal\my_module\Controller\ViewController::page'
  requirements:
    # Comma = AND, plus sign (+) = OR
    _permission: 'view my_module entries+administer my_module'
```

### `_role`

```yaml
my_module.editor:
  path: '/my-module/editor'
  requirements:
    _role: 'editor'
```

Prefer permissions over roles — permissions are configurable, role names are not.

### `_entity_access`

Lets the entity's own access handler decide:

```yaml
my_module.node_extra:
  path: '/node/{node}/extra'
  defaults:
    _controller: '\Drupal\my_module\Controller\NodeExtraController::page'
  requirements:
    _entity_access: 'node.update'
  options:
    parameters:
      node:
        type: entity:node
```

### `_custom_access` — Callable Check

```yaml
my_module.dynamic:
  path: '/my-module/{type}'
  defaults:
    _controller: '\Drupal\my_module\Controller\DynamicController::page'
  requirements:
    _custom_access: '\Drupal\my_module\Controller\DynamicController::access'
```

```php
public function access(AccountInterface $account, string $type): AccessResultInterface {
  $allowed = in_array($type, ['public', 'shared'], TRUE);

  return AccessResult::allowedIf($allowed && $account->hasPermission('view my_module entries'))
    ->cachePerPermissions()
    ->addCacheContexts(['url.path']);
}
```

### Combining Requirements

Multiple `requirements:` keys are AND-ed:

```yaml
requirements:
  _permission: 'view my_module entries'
  _role: 'authenticated'
  _custom_access: '\Drupal\my_module\Access\CustomChecker::check'
```

## Custom Access Checker Service

For reusable access logic across many routes, register a tagged service.

`my_module.services.yml`:

```yaml
services:
  my_module.access_checker:
    class: Drupal\my_module\Access\OwnsResourceChecker
    arguments: ['@entity_type.manager']
    tags:
      - { name: access_check, applies_to: _owns_resource }
```

```php
namespace Drupal\my_module\Access;

use Drupal\Core\Access\AccessResult;
use Drupal\Core\Access\AccessResultInterface;
use Drupal\Core\Entity\EntityTypeManagerInterface;
use Drupal\Core\Routing\Access\AccessInterface;
use Drupal\Core\Session\AccountInterface;
use Symfony\Component\Routing\Route;

class OwnsResourceChecker implements AccessInterface {

  public function __construct(
    protected EntityTypeManagerInterface $entityTypeManager,
  ) {}

  public function access(Route $route, AccountInterface $account, int $resource_id): AccessResultInterface {
    $resource = $this->entityTypeManager
      ->getStorage('my_resource')
      ->load($resource_id);

    if (!$resource) {
      return AccessResult::forbidden('Resource not found.');
    }

    return AccessResult::allowedIf($resource->getOwnerId() === $account->id())
      ->cachePerUser()
      ->addCacheableDependency($resource);
  }

}
```

Use it in any route:

```yaml
my_module.resource:
  path: '/resource/{resource_id}'
  requirements:
    _owns_resource: 'TRUE'
```

## Entity Access

### Entity Access Handler

For custom entity types, declare an access handler in the entity attribute:

```php
#[ContentEntityType(
  id: 'my_resource',
  // ...
  handlers: [
    'access' => 'Drupal\my_module\MyResourceAccessControlHandler',
  ],
)]
class MyResource extends ContentEntityBase { }
```

```php
namespace Drupal\my_module;

use Drupal\Core\Access\AccessResult;
use Drupal\Core\Access\AccessResultInterface;
use Drupal\Core\Entity\EntityAccessControlHandler;
use Drupal\Core\Entity\EntityInterface;
use Drupal\Core\Session\AccountInterface;

class MyResourceAccessControlHandler extends EntityAccessControlHandler {

  protected function checkAccess(EntityInterface $entity, $operation, AccountInterface $account): AccessResultInterface {
    /** @var \Drupal\my_module\Entity\MyResource $entity */
    return match ($operation) {
      'view' => AccessResult::allowedIfHasPermission($account, 'view my_resource')
        ->addCacheableDependency($entity),

      'update', 'delete' =>
        AccessResult::allowedIf(
          $account->hasPermission('administer my_resource')
          || ($account->id() === $entity->getOwnerId() && $account->hasPermission("$operation own my_resource"))
        )
        ->cachePerUser()
        ->addCacheableDependency($entity),

      default => AccessResult::neutral(),
    };
  }

  protected function checkCreateAccess(AccountInterface $account, array $context, $entity_bundle = NULL): AccessResultInterface {
    return AccessResult::allowedIfHasPermission($account, 'create my_resource');
  }

}
```

### `hook_ENTITY_TYPE_access` via `#[Hook]`

Modify access for entities defined elsewhere (e.g. nodes):

```php
namespace Drupal\my_module\Hook;

use Drupal\Core\Access\AccessResult;
use Drupal\Core\Access\AccessResultInterface;
use Drupal\Core\Entity\EntityInterface;
use Drupal\Core\Hook\Attribute\Hook;
use Drupal\Core\Session\AccountInterface;

class MyModuleAccessHooks {

  #[Hook('node_access')]
  public function nodeAccess(EntityInterface $entity, string $operation, AccountInterface $account): AccessResultInterface {
    if ($entity->bundle() !== 'confidential') {
      return AccessResult::neutral();
    }

    if ($operation === 'view') {
      return AccessResult::forbiddenIf(!$account->hasPermission('view confidential nodes'))
        ->cachePerPermissions()
        ->addCacheableDependency($entity);
    }

    return AccessResult::neutral();
  }

}
```

Register the class as a tagged service (see `hooks.md`).

### Field-Level Access

```php
#[Hook('entity_field_access')]
public function entityFieldAccess(
  string $operation,
  FieldDefinitionInterface $field_definition,
  AccountInterface $account,
  ?FieldItemListInterface $items = NULL,
): AccessResultInterface {
  if ($field_definition->getName() === 'field_internal_notes' && $operation === 'view') {
    return AccessResult::forbiddenIf(!$account->hasPermission('view internal notes'))
      ->cachePerPermissions();
  }

  return AccessResult::neutral();
}
```

## AccessResult API

Always return an `AccessResultInterface` and attach cacheability.

### Constructors

```php
AccessResult::allowed();
AccessResult::forbidden(string $reason = NULL);
AccessResult::neutral(string $reason = NULL);

AccessResult::allowedIf(bool $condition);
AccessResult::forbiddenIf(bool $condition);

AccessResult::allowedIfHasPermission($account, 'view content');
AccessResult::allowedIfHasPermissions($account, ['edit own content', 'edit any content'], 'OR');
```

### Cacheability — Required

```php
return AccessResult::allowedIf($condition)
  ->cachePerUser()                     // varies per user
  ->cachePerPermissions()              // varies per permission set (better than per-user)
  ->addCacheContexts(['url.query_args:filter'])
  ->addCacheTags(['node_list'])
  ->addCacheableDependency($entity)    // entity's tags + max-age
  ->setCacheMaxAge(3600);
```

**Default to `cachePerPermissions()`** when the result depends on permissions — it's far more cacheable than `cachePerUser()` because users with the same permission set share the cache entry.

### Combining Results

```php
$a = AccessResult::allowed()->cachePerUser();
$b = AccessResult::forbidden()->cachePerPermissions();

// AND — all must allow
$result = $a->andIf($b);

// OR — any may allow
$result = $a->orIf($b);
```

### Forbidden Wins

In any combination, **forbidden beats allowed**. If any subsystem returns forbidden, the operation is denied even if another returned allowed.

## Inside Controllers and Services

Inject the current user and check explicitly when route requirements aren't enough:

```php
use Drupal\Core\Session\AccountProxyInterface;

public function __construct(
  protected AccountProxyInterface $currentUser,
) {}

public function build(): array {
  if (!$this->currentUser->hasPermission('view my_module entries')) {
    throw new AccessDeniedHttpException();
  }
  // ...
}
```

For entity queries, **always** call `accessCheck(TRUE)` (see `entity-api.md`):

```php
$query = $this->entityTypeManager->getStorage('node')->getQuery()
  ->accessCheck(TRUE)
  ->condition('status', 1);
```

## Anonymous vs Authenticated

- `$account->isAnonymous()` — uid 0
- `$account->isAuthenticated()` — uid > 0

Cache contexts:
- `user` — varies per user
- `user.roles` — varies per role set (cheaper than `user`)
- `user.permissions` — varies per permission set (cheapest of the three)

## Best Practices

1. **Always attach cacheability** — `cachePerPermissions()`, `addCacheableDependency($entity)`, etc. An uncached `AccessResult` poisons dynamic page cache.
2. **Prefer `cachePerPermissions()` over `cachePerUser()`** — orders of magnitude more reuse.
3. **Use `_entity_access` on routes** when access is really an entity question — keeps logic in the access handler.
4. **Return `AccessResult::neutral()`**, not `forbidden`, when your check doesn't apply — let other checks decide.
5. **Reserve `restrict access: true`** for permissions that imply elevated trust (admin, content access bypass).
6. **Never bypass `accessCheck(TRUE)` on entity queries** unless the result is for a system context (cron, queue worker) that does not present data to a user.
7. **Define dynamic permissions via callbacks**, not by listing every variant in `permissions.yml`.
8. **Use `AccessResult::allowedIfHasPermission()`** rather than `if ($account->hasPermission(...))` returning a bool — it bakes in `user.permissions` cache context for you.
9. **Inject `AccountProxyInterface` (`current_user`)** into controllers/services — never `\Drupal::currentUser()`.
10. **Test access handlers with kernel tests** that flip permissions on a test account — see `testing-quality.md`.
