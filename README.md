<h1 align="center">Northstack · IS-01</h1>

<p align="center">Trace a request to rack B03 or cut grid power to a miniature data center in Reykjavík.</p>

<p align="center"><a href="https://djordje3002.github.io/Northstack-Demo/"><strong>Visit the facility ↗</strong></a> &nbsp; · &nbsp; Interactive 3D · Network routing · Power simulation</p>

[![Isometric view of the Reykjavík data center campus](./ns-Campus.png)](https://djordje3002.github.io/Northstack-Demo/)

[Data hall](https://djordje3002.github.io/Northstack-Demo/#hall) · [Network](https://djordje3002.github.io/Northstack-Demo/#network) · [Cooling](https://djordje3002.github.io/Northstack-Demo/#cooling) · [Power](https://djordje3002.github.io/Northstack-Demo/#power) · [Operations](https://djordje3002.github.io/Northstack-Demo/#control) · [Campus](https://djordje3002.github.io/Northstack-Demo/#campus)

## What happens when the grid goes down?

Open [Power](https://djordje3002.github.io/Northstack-Demo/#power) and choose **Power test**. Watch the batteries carry the load for 4.5 seconds while the generators start. When the indicators turn amber, choose **Restore grid** to switch back.

In [Network](https://djordje3002.github.io/Northstack-Demo/#network), choose **Trace request**. Follow the orange packet from the patch panel through the spine switch and overhead fiber to rack B03. **Follow packet** lets you step through the route at your own pace.

| Request trace | Backup power |
| :--- | :--- |
| ![Fiber connections at the patch panel during a request trace](./ns-trace.png) | ![Backup generators in the power room during a simulated outage](./ns-backup.png) |

## Inside the model

The orthographic camera keeps the equipment at a consistent scale as you orbit. Instanced geometry repeats rack parts across the hall. Inspection markers stay attached to components as the view changes. Open **Telemetry** and choose a reading to frame its equipment.

**Controls** · Drag to orbit and pinch or scroll to zoom. Use the arrow keys to switch zones, **F** for a clean view and **Esc** to return. On a phone, open the menu for the trace and power controls.

This repository hosts the compiled demo. The facility, telemetry and power events are simulated. All interactions run locally in the browser.

[Open the live demo ↗](https://djordje3002.github.io/Northstack-Demo/) · [More interactive projects](https://github.com/Djordje3002#03--creative-development--3d)
