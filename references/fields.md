# Fields, Widgets & Formatters

Custom fields are implemented as three coordinated plugin types:

- **Field type** — defines the data: properties, schema, validation, default values.
- **Field widget** — the form input used on entity edit pages.
- **Field formatter** — the rendered output on view modes.

All three are plugins discovered via PHP 8 attributes. See `plugin-api.md` for the underlying plugin system and `entity-api.md` for how fields attach to entities.

## Custom Field Type

### Definition

`src/Plugin/Field/FieldType/ColorItem.php`:

```php
namespace Drupal\my_module\Plugin\Field\FieldType;

use Drupal\Core\Field\Attribute\FieldType;
use Drupal\Core\Field\FieldItemBase;
use Drupal\Core\Field\FieldStorageDefinitionInterface;
use Drupal\Core\StringTranslation\TranslatableMarkup;
use Drupal\Core\TypedData\DataDefinition;

#[FieldType(
  id: 'color',
  label: new TranslatableMarkup('Color'),
  description: new TranslatableMarkup('Stores a hex color code with optional label.'),
  default_widget: 'color_default',
  default_formatter: 'color_swatch',
  category: 'general',
)]
class ColorItem extends FieldItemBase {

  public static function propertyDefinitions(FieldStorageDefinitionInterface $field_definition): array {
    $properties['hex'] = DataDefinition::create('string')
      ->setLabel(new TranslatableMarkup('Hex code'))
      ->setRequired(TRUE);

    $properties['label'] = DataDefinition::create('string')
      ->setLabel(new TranslatableMarkup('Label'));

    return $properties;
  }

  public static function schema(FieldStorageDefinitionInterface $field_definition): array {
    return [
      'columns' => [
        'hex' => [
          'type' => 'varchar',
          'length' => 7,
          'not null' => TRUE,
        ],
        'label' => [
          'type' => 'varchar',
          'length' => 64,
          'not null' => FALSE,
        ],
      ],
      'indexes' => [
        'hex' => ['hex'],
      ],
    ];
  }

  public function isEmpty(): bool {
    $hex = $this->get('hex')->getValue();
    return $hex === NULL || $hex === '';
  }

}
```

### Main Property

If the field has a primary value, declare it so `$entity->field_color->value` works:

```php
public static function mainPropertyName(): string {
  return 'hex';
}
```

### Validation Constraints

```php
use Drupal\Core\TypedData\DataDefinition;

public static function propertyDefinitions(FieldStorageDefinitionInterface $field_definition): array {
  $properties['hex'] = DataDefinition::create('string')
    ->setLabel(new TranslatableMarkup('Hex code'))
    ->setRequired(TRUE)
    ->addConstraint('Regex', [
      'pattern' => '/^#[0-9a-fA-F]{6}$/',
      'message' => 'Must be a 6-digit hex color (e.g. #ff0000).',
    ]);

  return $properties;
}
```

For complex validation, write a custom constraint and validator class — see `plugin-api.md` for the constraint plugin pattern.

### Field-Level Settings

Settings that apply to the field as configured on a bundle:

```php
public static function defaultFieldSettings(): array {
  return [
    'allowed_palette' => [],
  ] + parent::defaultFieldSettings();
}

public function fieldSettingsForm(array $form, FormStateInterface $form_state): array {
  $element['allowed_palette'] = [
    '#type' => 'textarea',
    '#title' => $this->t('Allowed palette'),
    '#description' => $this->t('One hex code per line.'),
    '#default_value' => implode("\n", $this->getSetting('allowed_palette') ?? []),
  ];

  return $element;
}
```

### Computed Fields

Fields whose value is derived rather than stored:

```php
#[FieldType(
  id: 'computed_full_name',
  label: new TranslatableMarkup('Full name'),
  default_formatter: 'string',
  no_ui: TRUE,
)]
class ComputedFullNameItem extends FieldItemBase {

  public static function propertyDefinitions(FieldStorageDefinitionInterface $field_definition): array {
    $properties['value'] = DataDefinition::create('string')
      ->setLabel(new TranslatableMarkup('Full name'))
      ->setComputed(TRUE)
      ->setClass(FullNameComputed::class);

    return $properties;
  }

  public static function schema(FieldStorageDefinitionInterface $field_definition): array {
    return ['columns' => []];
  }

}
```

The computed property class extends `\Drupal\Core\TypedData\TypedData` and implements `getValue()`.

## Custom Field Widget

`src/Plugin/Field/FieldWidget/ColorDefaultWidget.php`:

```php
namespace Drupal\my_module\Plugin\Field\FieldWidget;

use Drupal\Core\Field\Attribute\FieldWidget;
use Drupal\Core\Field\FieldItemListInterface;
use Drupal\Core\Field\WidgetBase;
use Drupal\Core\Form\FormStateInterface;
use Drupal\Core\StringTranslation\TranslatableMarkup;

#[FieldWidget(
  id: 'color_default',
  label: new TranslatableMarkup('Color picker'),
  field_types: ['color'],
)]
class ColorDefaultWidget extends WidgetBase {

  public static function defaultSettings(): array {
    return [
      'show_label' => TRUE,
    ] + parent::defaultSettings();
  }

  public function settingsForm(array $form, FormStateInterface $form_state): array {
    $element['show_label'] = [
      '#type' => 'checkbox',
      '#title' => $this->t('Show label field'),
      '#default_value' => $this->getSetting('show_label'),
    ];

    return $element;
  }

  public function settingsSummary(): array {
    return [
      $this->getSetting('show_label')
        ? $this->t('Label field shown')
        : $this->t('Label field hidden'),
    ];
  }

  public function formElement(FieldItemListInterface $items, $delta, array $element, array &$form, FormStateInterface $form_state): array {
    $element['hex'] = [
      '#type' => 'color',
      '#title' => $this->t('Color'),
      '#default_value' => $items[$delta]->hex ?? '#000000',
    ];

    if ($this->getSetting('show_label')) {
      $element['label'] = [
        '#type' => 'textfield',
        '#title' => $this->t('Label'),
        '#default_value' => $items[$delta]->label ?? '',
        '#maxlength' => 64,
      ];
    }

    return $element;
  }

}
```

### Massage Form Values

Transform raw form input before it reaches the field item:

```php
public function massageFormValues(array $values, array $form, FormStateInterface $form_state): array {
  foreach ($values as &$value) {
    $value['hex'] = strtolower($value['hex']);
  }
  return $values;
}
```

## Custom Field Formatter

`src/Plugin/Field/FieldFormatter/ColorSwatchFormatter.php`:

```php
namespace Drupal\my_module\Plugin\Field\FieldFormatter;

use Drupal\Core\Field\Attribute\FieldFormatter;
use Drupal\Core\Field\FieldItemListInterface;
use Drupal\Core\Field\FormatterBase;
use Drupal\Core\Form\FormStateInterface;
use Drupal\Core\StringTranslation\TranslatableMarkup;

#[FieldFormatter(
  id: 'color_swatch',
  label: new TranslatableMarkup('Color swatch'),
  field_types: ['color'],
)]
class ColorSwatchFormatter extends FormatterBase {

  public static function defaultSettings(): array {
    return [
      'size' => 24,
    ] + parent::defaultSettings();
  }

  public function settingsForm(array $form, FormStateInterface $form_state): array {
    $element['size'] = [
      '#type' => 'number',
      '#title' => $this->t('Swatch size (px)'),
      '#default_value' => $this->getSetting('size'),
      '#min' => 8,
      '#max' => 128,
    ];

    return $element;
  }

  public function settingsSummary(): array {
    return [
      $this->t('Size: @size px', ['@size' => $this->getSetting('size')]),
    ];
  }

  public function viewElements(FieldItemListInterface $items, $langcode): array {
    $elements = [];
    $size = (int) $this->getSetting('size');

    foreach ($items as $delta => $item) {
      $elements[$delta] = [
        '#theme' => 'color_swatch',
        '#hex' => $item->hex,
        '#label' => $item->label,
        '#size' => $size,
        '#cache' => [
          'tags' => $item->getEntity()->getCacheTags(),
        ],
      ];
    }

    return $elements;
  }

}
```

### Dependency Injection in Formatters

Override `create()` to inject services:

```php
use Drupal\Core\File\FileUrlGeneratorInterface;
use Symfony\Component\DependencyInjection\ContainerInterface;

public function __construct(
  $plugin_id,
  $plugin_definition,
  \Drupal\Core\Field\FieldDefinitionInterface $field_definition,
  array $settings,
  $label,
  $view_mode,
  array $third_party_settings,
  protected FileUrlGeneratorInterface $fileUrlGenerator,
) {
  parent::__construct($plugin_id, $plugin_definition, $field_definition, $settings, $label, $view_mode, $third_party_settings);
}

public static function create(ContainerInterface $container, array $configuration, $plugin_id, $plugin_definition): static {
  return new static(
    $plugin_id,
    $plugin_definition,
    $configuration['field_definition'],
    $configuration['settings'],
    $configuration['label'],
    $configuration['view_mode'],
    $configuration['third_party_settings'],
    $container->get('file_url_generator'),
  );
}
```

## Base Fields on Custom Entities

For fields that are part of an entity's structure (not field UI), define them in `baseFieldDefinitions()`:

```php
use Drupal\Core\Entity\EntityTypeInterface;
use Drupal\Core\Field\BaseFieldDefinition;

public static function baseFieldDefinitions(EntityTypeInterface $entity_type): array {
  $fields = parent::baseFieldDefinitions($entity_type);

  $fields['title'] = BaseFieldDefinition::create('string')
    ->setLabel(new TranslatableMarkup('Title'))
    ->setRequired(TRUE)
    ->setSettings([
      'max_length' => 255,
    ])
    ->setDisplayOptions('form', [
      'type' => 'string_textfield',
      'weight' => -10,
    ])
    ->setDisplayOptions('view', [
      'type' => 'string',
      'weight' => -10,
      'label' => 'hidden',
    ])
    ->setDisplayConfigurable('form', TRUE)
    ->setDisplayConfigurable('view', TRUE);

  $fields['color'] = BaseFieldDefinition::create('color')
    ->setLabel(new TranslatableMarkup('Brand color'))
    ->setDisplayConfigurable('form', TRUE)
    ->setDisplayConfigurable('view', TRUE);

  return $fields;
}
```

## Theme Hook for Field Output

Register a theme hook for the formatter (see `render-theming.md`):

```php
use Drupal\Core\Hook\Attribute\Hook;

#[Hook('theme')]
public function theme(): array {
  return [
    'color_swatch' => [
      'variables' => [
        'hex' => NULL,
        'label' => NULL,
        'size' => 24,
      ],
      'template' => 'color-swatch',
    ],
  ];
}
```

`templates/color-swatch.html.twig`:

```twig
<span class="color-swatch"
      style="background-color: {{ hex }}; width: {{ size }}px; height: {{ size }}px;"
      title="{{ label ?: hex }}"
      aria-label="{{ label ?: hex }}"></span>
```

## Field Access

Restrict access to a field on a per-entity or per-account basis. See `access.md` for the access system; the field-specific hook is:

```php
use Drupal\Core\Hook\Attribute\Hook;
use Drupal\Core\Access\AccessResult;
use Drupal\Core\Access\AccessResultInterface;
use Drupal\Core\Field\FieldDefinitionInterface;
use Drupal\Core\Field\FieldItemListInterface;
use Drupal\Core\Session\AccountInterface;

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

## Default Values

Provide default values for new entities:

```php
public static function defaultBaseFieldValues(EntityTypeInterface $entity_type): array {
  return [
    'status' => 1,
  ];
}
```

For field config (configurable fields), set defaults via the field config UI or in `default_field_settings`.

## Best Practices

1. **Always implement `isEmpty()`** — Drupal uses it to skip empty deltas on save.
2. **Define a `mainPropertyName()`** when the field has a primary scalar — it enables `$entity->field->value` shorthand.
3. **Add schema indexes** for fields you query or filter on.
4. **Validate at the property level** with constraints rather than in the widget — constraints run in API contexts (REST, JSON:API), widgets do not.
5. **Use computed properties** for derived data instead of duplicating it on save.
6. **Inject services** in formatters and widgets via `create()` — never call `\Drupal::service()`.
7. **Add cache metadata** on every formatter render array — at minimum the entity's cache tags.
8. **Mark fields `setDisplayConfigurable()`** if they should appear in Manage Form Display / Manage Display.
9. **Provide settings forms** for both widget and formatter — never hardcode UI choices.
10. **Test field types with kernel tests**, widgets and formatters with functional tests — see `testing-quality.md`.
