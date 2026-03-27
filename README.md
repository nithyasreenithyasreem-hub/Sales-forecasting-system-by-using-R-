# Load required library
library(forecast)

# Step 1: Load dataset
data <- read.csv("C:/Users/NITHYA SREE M/Downloads/archive (7)/train.csv")

# Step 2: Convert Date column to Date format
data$Date <- as.Date(data$Date)

# Step 3: Sort data by Date
data <- data[order(data$Date), ]

# Step 4: Filter one store (Store = 1)
store1 <- subset(data, Store == 1)

# Step 5: Remove zero sales
store1 <- subset(store1, Sales > 0)

# Step 6: Convert to Time Series
sales_ts <- ts(store1$Sales, frequency = 365)

# Step 7: Plot original sales data
plot(sales_ts, main = "Store Sales Data", col = "skyblue")

# Step 8: Apply ARIMA model
model <- auto.arima(sales_ts)

# Step 9: Forecast next 30 days
forecast_sales <- forecast(model, h = 30)

# Step 10: Plot forecast result
plot
