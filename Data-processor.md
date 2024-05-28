# Data Process

### Overview
Processes raw market data for real-time and delayed feeds.


### Implementation:
* Receives data from Market Data Ingestor.
* Splits data into real-time and delayed streams.
* Delayed data stream is held for a configurable time period.
* Error handling and logging.