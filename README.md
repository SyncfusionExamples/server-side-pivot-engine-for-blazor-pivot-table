# Server Side Pivot Engine for Blazor Pivot Table

Introduced a server-side engine where all the pivot calculations, filtering, sorting, etc. are done. Then, the information to be displayed in the viewport will be passed to the client side. This prevents transferring the entire data source to a browser, which reduces network traffic and increases rendering performance of the [Blazor Pivot Table](https://www.syncfusion.com/blazor-components/blazor-pivot-table) especially where there are millions of data. It works best when virtual scrolling is enabled. The engine supports different kinds of data sources such as collections, JSON, CSV, DataTable, and dynamic types.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`PivotController.csproj`) file.
* Restore the NuGet packages.
* Run the application, it will be hosted in the localhost URL `http://localhost:61379`.
* Now, open the [PivotTable](./Sample/PivotTable/) project, map the hosted URL in the **Home.razor** file, run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder (**PivotController**) in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `PivotController.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application, it will be hosted in the localhost URL `http://localhost:61379`.

```bash
dotnet run
```

* Now, open the [PivotTable](./Sample/PivotTable/) project
* Ensure that you are in the repository root directory where the `PivotTable.csproj` file is located.
* Map the hosted URL in the **Home.razor** file.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

* **Documentation**: https://help.syncfusion.com/grid-sdk/blazor/pivot-table/server-side-pivot-engine