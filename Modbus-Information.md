## What is Modbus?

Modbus is a low-level data protocol, often used when devices communicate with each other. Sigenstor devices include a Modbus interface that can provide real-time access to many details about the energy system.

## How does Sig Companion use Modbus?

By default, Sig Companion gets all of its data from Sigenergy's cloud API. Your system regularly sends data back to Sigenergy, and this cloud API allows access to some of this data, including historical energy usage stats and real-time power data. However, Sigenergy only allows most data to be queried once every 5 minutes. This is fine for the energy totals, but it is less than ideal for real-time power flow and battery state-of-charge data.

To get around this, you can configure Sig Companion to read live data from the Modbus interface. When correctly configured, Sig Companion polls Modbus every 10 seconds. Note, Modbus is only available over your local network, so if you are on a different network the app will fall back to using the cloud API for all data.

## How do I configure it?

1. Turn on Modbus in your MySign app. You'll find this under **Settings > System Settings > Modbus TCP Server Settings**. Switch on the toggle switch and make a note of the IP address shown there.
   - If the option to activate it does not show or work, you might need to ask your installer to enable it for you

3. In Sig Companion, click Settings and toggle on **Get realtime data from Modbus interface**. (The same option is also shown to you when you run the app the first time)

4. This will reveal some additional settings. Paste the IP address you copied earlier into the **IP Address** field. You should leave **Port** with the default value (502) unless your installer configured it differently.

<img width="740" height="257" alt="image" src="https://github.com/user-attachments/assets/c0e87e47-5d3d-44b8-a181-59ab15eaf63e" />


5. Click Back to leave settings and return to the dashboard.
