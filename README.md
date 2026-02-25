\# Task 13: Monitoring Basics Using Prometheus \& Grafana



\## Tools Used

\- Prometheus v2.45.0

\- Grafana v10.2.0

\- Windows Exporter v0.24.0



\## Objective

Set up a monitoring stack using Prometheus and Grafana to observe 

system metrics like CPU, Memory, and Disk usage on Windows.



---



\## Setup Steps



\### 1. Install Prometheus

```powershell

Invoke-WebRequest -Uri "https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.windows-amd64.zip" -OutFile "$env:USERPROFILE\\Downloads\\prometheus.zip"



Expand-Archive -Path "$env:USERPROFILE\\Downloads\\prometheus.zip" -DestinationPath "$env:USERPROFILE\\Downloads\\prometheus"

```



\### 2. Install Windows Exporter

```powershell

Invoke-WebRequest -Uri "https://github.com/prometheus-community/windows\_exporter/releases/download/v0.24.0/windows\_exporter-0.24.0-amd64.exe" -OutFile "$env:USERPROFILE\\Downloads\\windows\_exporter.exe"



.\\windows\_exporter-0.24.0-amd64.exe

```



\### 3. Configure prometheus.yml

```yaml

global:

&nbsp; scrape\_interval: 15s



scrape\_configs:

&nbsp; - job\_name: 'prometheus'

&nbsp;   static\_configs:

&nbsp;     - targets: \['localhost:9090']



&nbsp; - job\_name: 'windows\_exporter'

&nbsp;   static\_configs:

&nbsp;     - targets: \['localhost:9182']

```



\### 4. Start Prometheus

```powershell

cd C:\\prometheus\\prometheus-2.45.0.windows-amd64

.\\prometheus.exe --config.file=prometheus.yml

```



\### 5. Install \& Start Grafana

```powershell

Invoke-WebRequest -Uri "https://dl.grafana.com/oss/release/grafana-10.2.0.windows-amd64.zip" -OutFile "$env:USERPROFILE\\Downloads\\grafana.zip"



Expand-Archive -Path "$env:USERPROFILE\\Downloads\\grafana.zip" -DestinationPath "$env:USERPROFILE\\grafana"



cd "$env:USERPROFILE\\grafana\\grafana-10.2.0"

.\\bin\\grafana-server.exe

```



\### 6. Connect Prometheus to Grafana

\- Open http://localhost:3000

\- Go to Configuration → Data Sources → Add Prometheus

\- URL: http://localhost:9090

\- Save \& Test



\### 7. Import Dashboard

\- Dashboard ID: 10467 (Windows Node Exporter)



\### 8. Simulate CPU Load

```powershell

$job = Start-Job { while($true) { $x = 1..10000 | % { $\_ \* $\_ } } }

Start-Sleep -Seconds 60

Stop-Job $job; Remove-Job $job

```



---



\## Screenshots

\### Prometheus Running

!\[Prometheus](screenshots/prometheus.png)



\### Grafana Dashboard

!\[Grafana Dashboard](screenshots/grafana\_dashboard.png)



\### Data Source Connected

!\[Data Source](screenshots/datasource.png)



---



\## Services \& Ports

| Service | Port |

|---|---|

| Prometheus | http://localhost:9090 |

| Windows Exporter | http://localhost:9182 |

| Grafana | http://localhost:3000 |



---



\## Key Metrics Monitored

\- CPU Usage %

\- Memory Usage %

\- Disk Usage %

\- Network Traffic



\## Outcome

Successfully set up a full monitoring stack on Windows using 

Prometheus and Grafana. Observed real-time system metrics and 

simulated CPU load to verify dashboard responsiveness.

