# Zeuge in Brief
Zeuge is a free & open-source Internet of Things (IoT) information sharing service platform. It provides, per-user: devices metadata sharing, per-sensor data and diagram sharing, and users social communications.
* Devices metadata sharing: users can find their boards, shields, sensors, breakouts, etc. in the devices catalogue and register their device-instances. Other users can view, comment, like, favorite, or even fork the device-instances.
* Data sharing: users can register sensor/device as shared, and then can PUT (1-dimensional) data stream, and then GET data in sequence, per-sensor / per-device. As private data stream, the r/w is restricted to the owner. As public/limited data stream (if the owner prefer to sharing with others), all authorized users (configured by the owner) can GET data, as long as the receiving client is connected (no cache for disconnected).
* Data diagram sharing: latest N data-series of each shared sensor data stream can be plotted as diagram. Users can view, customize, and share the (dynamic) diagram. Similar as the data, others access to the diagram is controlled by owner's authorization.
* Users social communication: 
