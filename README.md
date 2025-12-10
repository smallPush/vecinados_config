# Vecinados Config

This module allows you to hide specific fields or groups of fields on the user edit form (`user/x/edit`) based on the current user's role.

## Configuration

Currently, the configuration is handled directly in the code in `vecinados_config.module`.

### How to customize

1. Open `vecinados_config.module`.
2. Locate the `vecinados_config_form_user_form_alter` function.
3. Update the `$restricted_roles` array with the machine names of the roles for which you want to hide the fields.
   ```php
   $restricted_roles = ['content_editor', 'subscriber'];
   ```
4. Update the `$fields_to_hide` array with the machine names of the fields or field groups you want to hide.
   ```php
   $fields_to_hide = [
     'field_example',
     'group_example',
   ];
   ```

## Requirements

* Drupal 10
