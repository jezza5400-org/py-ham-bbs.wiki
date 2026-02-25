# Welcome to the py-ham-bbs wiki!

```mermaid
flowchart LR

	%% --- Students (Outside the Server) ---
	S1["Student 1"]
	S2["Student 2"]
	SN["Student N"]

	S1 <--> W
	S2 <--> W
	SN <--> W

	%% --- Python Wrapper ---
	subgraph HUB["Internal Wrapper (Debian Server)"]
		W["Python Script<br/>(TX/RX Pipeline)"]
		W <--"TCP"--> RIG["Rigctld (CAT/CI-V)"]
		W <--"TCP"--> DW["Direwolf (KISS Modem)"]
	end

	%% --- Radio Hardware ---
	RIG <--"Serial: CI-V"--> RADIO["IC-705 Radio"]
	DW <--"USB (soundcard)"--> RADIO
```