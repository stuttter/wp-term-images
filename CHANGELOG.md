# Changelog

## Unreleased

## 2.2.1 (2026-12-04)

- Declare compatibility with WordPress 7.2.

## 2.2.0 (2026-09-16)

- Expose the image attachment ID through term metadata in the WordPress REST
  API, with a filter to disable exposure.
- Allow sites to restrict the taxonomies that use the term-image interface.
- Add enforceable WordPress and PHP compatibility coding standards and format
  the production PHP consistently.

## 2.1.3 (2026-09-16)

- Require WordPress 6.4 or newer.

## 2.1.2 (2026-09-14)

- Republish the verified package through corrected WordPress.org distribution
  automation.

## 2.1.1 (2026-09-14)

- Refresh release packaging and distribution metadata.

## 2.1.0 (2026-09-13)

- Preserve existing images during programmatic term updates that do not submit
  the WP Term Images field.
- Avoid intercepting unrelated `meta_value` and `meta_value_num` term queries.
- Require PHP 7.4 and test through PHP 8.4.
- Add PHPUnit regression coverage and the shared project foundation.

## 2.0.0 (2019-05-30)

- Update the term-meta user-interface base class.

## 1.0.0 (2017-01-16)

- Improve stability and JavaScript edge-case handling.
- Correct text-domain usage.

## Earlier releases

See `readme.txt` and the repository history for earlier changes.
