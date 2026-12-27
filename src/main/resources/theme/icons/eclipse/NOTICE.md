# Eclipse icons

The SVG files in this directory come from the Eclipse projects below and are licensed under the
Eclipse Public License 2.0 (see `LICENSE`, https://www.eclipse.org/legal/epl-2.0).

Eclipse Platform (https://github.com/eclipse-platform/eclipse.platform),
from `debug/org.eclipse.debug.ui/icons/full/obj16`:

- `file_obj.svg`, `fldr_obj.svg`, `prj_obj.svg`

Eclipse JDT UI (https://github.com/eclipse-jdt/eclipse.jdt.ui),
from `org.eclipse.jdt.ui/icons/full`:

- `class_abstract_obj.svg`: combines `obj16/class_obj.svg` and `ovr16/abstract_co.svg`
- all other SVG files: from `obj16`

Modifications: the RDF `<metadata>` blocks were removed from the SVG files because IntelliJ does not support
them. Apart from the combined icon, the graphics are unchanged.

SPDX-License-Identifier: EPL-2.0
