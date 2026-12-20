# BPA Ü2 – RPA Implementation with UiPath

Course: CS-401 Business Process Automation, WiSe 2026/2027

## What this project does

This project automates a fragment of the "Ordering an item (online)" process modelled in Ü1: the **item availability check** of the online shop lane (`check item availability` followed by the XOR gateway `items available / items unavailable`).

The robot

1. reads the incoming orders from `data/orders.csv` (simulating the "Order details" data object),
2. looks up each ordered product in the stockroom web page `data/inventory.html` (type the product name, click *Search*, scrape the available units),
3. compares the available units with the ordered quantity,
4. logs the decision: enough stock → order can continue, not enough stock → order is cancelled,
5. repeats this for every order in the file,
6. saves the results of all checks in a timestamped CSV report in `reports/`.

The web page is a small self-made demo of a warehouse inventory lookup with 15 products. The orders are simulated sample data.

## Requirements

* Windows
* UiPath Studio 27.0 (Modern design experience, VB expressions). Dependencies are listed in `project.json` and restored when the project is opened.
* **Firefox** with the UiPath browser extension enabled (Studio → Tools → UiPath Extensions)
* Python 3 (only to serve the demo page locally; any other local web server on port 5500 works as well, e.g. the VS Code *Live Server* extension)

## IMPORTANT: the website must be open before starting

The robot attaches to an **already opened Firefox window**. It does not start the web server itself. Before running the process:

1. Start a local web server in the **repository root** on port 5500:

```
   python -m http.server 5500
   ```

2. Open **Firefox** and go to [http://127.0.0.1:5500/data/inventory.html](http://127.0.0.1:5500/data/inventory.html). The window title has to be `Stockroom | Inventory lookup`.
3. Leave this window open and in the foreground while the robot runs.

The project was developed and tested **with Firefox only**. Other browsers were not tested.

## How to run

1. Clone this repository:

```
   git clone https://github.com/Elociraptor/BPA\_uebung2.git
   ```

2. Open `project.json` in UiPath Studio and wait until the dependencies are restored.
3. Prepare the website in Firefox as described above.
4. Run `Main.xaml` with **Run** (Ctrl+F5), not Debug.
5. Watch the **Output** panel: for every order the robot logs the order, the available stock and the decision.
6. Open the latest `reports/raport\_yyyy-MM-dd\_HH-mm-ss.csv` file. It contains one row per order with the order ID (`OrderId`), time of the check (`CheckedAt`), decision (`Status`) and reason for insufficient stock (`Reason`).

The path to the order file (`data\\orders.csv`) is relative to the project folder, so the project can be started from any location.

### Expected result for the sample data

|OrderID|Product|Ordered|In stock|Decision|
|-|-|-|-|-|
|1001|Lenovo ThinkPad T14 Gen 4|3|10|available → proceed|
|1002|Logitech MX Master 3S|5|2|not available → cancel|
|1003|Lenovo ThinkVision P27h-30|1|0|not available → cancel|
|1004|Anker 565 USB-C Hub|10|24|available → proceed|
|1005|Ergotron LX Desk Mount|4|3|not available → cancel|

## Repository structure

|Path|Content|
|-|-|
|`Main.xaml`|The workflow|
|`project.json`|UiPath project definition and dependencies|
|`data/orders.csv`|Sample orders (input)|
|`data/inventory.html`|Demo stockroom web page that the robot scrapes|
|`recording.mp4`|Screencast of the robot processing the sample orders|
|`reports/`|Timestamped CSV reports (output)|
|`.objects/`, `.screenshots/`, `.storage/`|UI element definitions and screenshots created by Studio|

## Implemented requirements

|Requirement|Implementation|
|-|-|
|Files/folders handling|`Read CSV` loads `data\\orders.csv` into a DataTable (relative path) and `Write CSV` saves the results in `reports/`|
|Screen scraping|`Get Text` reads the available units from the result field (`#stock`) of the web page|
|Browser actions|`Use Application/Browser` attaches to the Firefox window; `Type Into` enters the product name, `Click` presses *Search*|
|Loops / decisions|`For Each Row in Data Table` loops over the orders; `If` compares stock and ordered quantity|

## Known limitations

* The website must be served and opened manually before the start (see above).
* The robot logs each decision and includes it in the CSV report. It does not update stock levels or actually place or cancel orders.
* The orders and the stockroom page are simulated data, no real shop system is connected.

## Screencast

[Watch the robot process the five sample orders](recording.mp4)