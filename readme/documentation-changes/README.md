# Documentation updates

This page summarizes notable changes to the **VisioAutomation** documentation so returning readers can find what's new without re-reading every page.

[2026-09 doc updates](2026-09-doc-updates.md) - Models pages checked against the source, new data table and XML model pages, and a pass for the 3.1.0 release

[2026-05 doc updates](2026-05-doc-updates.md) - A major doc overhaul after years of inactivity

## 2026-12: NuGet 5.1.0 release

* Notes that said "unreleased" are now plain version statements:
  * [Directed graph XML format](../../directed-graph-xml.md): connector masters for a document or a single connector, and more hyperlink attributes.
  * [Data table model](../../models/data-table.md): `ColumnWidths` and `RowHeights`, and the argument checks.
  * [client.Model](../../visio-scripting/model.md): connector styling carried by the document.
  * [client.Document](../../visio-scripting/document.md): `OpenOriginalDocument`, and a correction that `OpenDocument` opens an unsaved copy.
* Updated [Version compatibility](../../version-compatibility.md) for 5.1.0.

## 2026-11: NuGet 5.0.0 release

NuGet 5.0.0 shipped, and the pages that described its changes as unreleased now state them as plain facts. The Box geometry, form page model and `client.Developer` pages are gone, because those APIs were removed. [client.Model](../../visio-scripting/model.md) lists the renamed draw methods (`DrawGridIntoPage`, `DrawDataTableModelIntoPage`, `DrawXmlModelIntoPage`, `DrawOrgChartDocument`) with the old names, and the [Data table model](../../models/data-table.md) page no longer describes the `DrawDataTable` method, which is now internal. Code samples that used the obsolete `.Value` member now use `Formula`. Every C# block in these docs is now compiled as part of the library's build, so a renamed or removed member in a sample fails the build. The [Version compatibility](../../version-compatibility.md) page has the new row.

## 2026-11: NuGet 4.0.0 release

NuGet 4.0.0 shipped. It raises the minimum .NET Framework runtime from 4.5.2 to 4.7.2, with no removed or renamed public members. The [Version compatibility](../../version-compatibility.md) page has the new row and a note on what to do for projects on older frameworks, and the [Compiling](../../compiling.md) page now lists only the 4.7.2 reference assemblies. See [2026-09 doc updates](2026-09-doc-updates.md).

## 2026-09: Models documentation accuracy pass

Every page covering the [`VisioAutomation.Models`](https://github.com/saveenr/VisioAutomation/tree/master/VisioAutomation_2010/VisioAutomation.Models) project was reviewed against the source and corrected, including a `scalingfactor` explanation that had the spacing backwards, an unsupported undo claim, wrong Box and Grid examples, and incomplete layout-style enum lists. The [Container layout](../../models/layouts-container.md) now has coverage, and the [Org charts](../../models/org-charts.md) XML schema is documented. See [2026-09 doc updates](2026-09-doc-updates.md) for the full list.

## 2026-09: Data table model and XML model

Added [Data table model](../../models/data-table.md) and [XML model](../../models/xml-model.md) under **Diagram models**, with C# and PowerShell examples. They describe both the current behavior and the fixes in source that are unreleased after NuGet 3.1.0. See [2026-09 doc updates](2026-09-doc-updates.md).

## 2026-05: Version compatibility reference

Added a new [Version compatibility](../../version-compatibility.md) page (under the **Reference** section) that maps each released `VisioAutomation2010` NuGet version to its target framework, C# language level, Visio PIA baseline, and bundled-PIA layout. The modern era (`2.6.0` and `3.0.0`) is sourced from the in-repo csproj and nuspec at each tag; the 2017-era `1.x` and `2.x` releases are summarized as a single best-effort row. Cross-links to the matching [PowerShell module compatibility table](https://saveenr.gitbook.io/visiopowershell/developer-info/version-compatibility). Closes [issue #161](https://github.com/saveenr/VisioAutomation/issues/161).

## 2026-05: VisioAutomation.Models documentation (Tier 3)

Closed the last remaining tier of the .NET-side doc audit by adding six pages under a new `models/` subsection of "Diagram models", covering everything in the [`VisioAutomation.Models`](https://github.com/saveenr/VisioAutomation/tree/master/VisioAutomation_2010/VisioAutomation.Models) project. The new pages are [Declarative DOM](../../models/dom.md), [Layouts: Tree, Grid, Box](../../models/layouts.md), [Directed graph](../../models/directed-graph.md) (paired with the existing XML-format page), [Layout styles](../../models/layout-styles.md), [Org charts](../../models/org-charts.md), and Form pages. Each page leads with a working code snippet adapted from the in-repo `VTest.Models/` test suite, then walks through the public API surface, with cross-links to the underlying shape and layout primitives where relevant. Closes [issue #132](https://github.com/saveenr/VisioAutomation/issues/132).

