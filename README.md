# Blazor DataGrid - Customize Filter Popup Using CSS

## Overview

This sample demonstrates how to customize the filter dialog popup dimensions for specific columns in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) by using CSS. The implementation focuses on modifying the appearance of the Excel-style filter popup, allowing developers to control the width and height of the filter dialog independently from the default DataGrid styling. This approach is useful when filter content requires additional display space or when application-specific design requirements mandate customized filter dialog dimensions. The sample provides a practical reference for adjusting filter popup presentation without modifying the DataGrid filtering functionality.

## Key Features

- Demonstrates customization of the Syncfusion Blazor DataGrid filter dialog popup using CSS.
- Shows how to modify the width of filter popups for specific DataGrid columns.
- Demonstrates how to control filter popup height for improved usability.
- Uses CSS styling techniques to customize filter UI presentation without affecting filtering behavior.
- Provides a practical example of targeting DataGrid filter dialog elements through custom styles.
- Focuses specifically on filter popup appearance rather than custom filter logic.
- Maintains the built-in Syncfusion DataGrid filtering functionality while applying custom visual styling.
- Serves as a reference implementation for UI customization scenarios involving DataGrid filtering components.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Clone or download this repository.
* Open the project (`CustomFilterPopup.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomFilterPopup.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project Structure

* `Components/Pages/DataGridFeatures.razor` — hosts the Syncfusion Blazor DataGrid and the filter popup customization.
* `Components/Layout/` — contains the main layout and navigation menu.

## References

**Documentation**:

* https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app
* https://help.syncfusion.com/grid-sdk/blazor/data-grid/filtering

**Live example**:

* https://blazor.syncfusion.com/demos/datagrid/excel-like-filter?theme=fluent2

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid Filtering documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/filtering

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
