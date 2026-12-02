# SPDX-License-Identifier: X11 OR AGPL-3.0-or-later
# Copyright (C) 2026 Enrico Weigelt, metux IT consult <info@metux.net>

project(
  'iris-proto',
  'c',
  version: '0.1.0',
  meson_version: '>=0.60.0',
  default_options: [
    'c_std=c11',
    'warning_level=3',
    'werror=true',
  ],
)

pkgconfig = import('pkgconfig')

iris_inc = include_directories('include')

install_data(
  'spec/irisproto.txt',
  install_dir: get_option('datadir') / 'doc' / 'iris-proto',
)

install_headers(
  'include/X11/iris/iris.h',
  subdir: 'X11/iris',
)

pkgconfig.generate(
  name: 'Iris Protocol',
  filebase: 'iris-proto',
  description: 'Public headers for the Iris X11 color management protocol',
  version: meson.project_version(),
)

header_check = executable(
  'iris-header-check',
  'tests/header-check.c',
  include_directories: iris_inc,
  c_args: ['-Wpedantic'],
)

test('public-header-compile', header_check)
