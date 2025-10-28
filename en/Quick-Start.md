English | [中文](../zh/Quick-Start)

# Quick Start

## 1) Open the Tool Window
1. Open your project in IntelliJ IDEA
2. Click the “Intercept Wave” icon on the left toolbar
3. You’ll see a multi-tab service control panel

## 2) Global Actions (v2.0)
- Start All: start all Enabled groups
- Stop All: stop currently running services
- Configure: open the configuration dialog to manage groups centrally

## 3) Control a Single Service
- Switch tabs to select a group (e.g., “User Service”, “Order Service”)
- Panel shows: enabled state, running state, service URL
- Click “Start Service / Stop Service” per group

## 4) Add/Edit Groups
- Click “Configure” to open the dialog
- Add/delete groups, or reorder using left/right arrows
- Set port, intercept prefix, base URL, strip prefix, global cookie, enabled
- Add Mock APIs: set path/method/status/delay/mock data/enabled/use global cookie

## 5) Run and Verify
- Once started, the panel shows Running and the access URL (e.g., `http://localhost:8888`)
- IDEA’s Run tool window shows “Intercept Wave Mock Server” with color logs
- Visit `http://localhost:8888/` for a JSON welcome/status page

For details, see [[en/Configuration-Guide]], [[en/Path-Matching]], and [[en/Config-and-Migration]].

Back to [[en/Home]].
