# Guidance Facebook Auto Poster

## Overview

Guidance Facebook Auto Poster is a .NET console application that automatically publishes daily guidance messages to a Facebook page using the Facebook Graph API.

The application reads guidance content for a specific date, generates a schedule between a start and end date, and publishes each message to a configured Facebook page.

This project is useful for:

- Daily motivational posts
- Religious or spiritual guidance publications
- Educational content scheduling
- Social media automation
- Content calendar management

---

## Features

- Automatically posts content to a Facebook page
- Supports scheduling posts for a range of dates
- Reads daily guidance messages from a local data source
- Uses the Facebook Graph API
- Configurable Facebook Page ID and Access Token
- Fully automated bulk publishing

---

## How It Works

The application performs the following steps:

1. Loads application configuration.
2. Creates a Facebook API client.
3. Initializes a date range.
4. Iterates through every day in the specified range.
5. Retrieves content for the current date.
6. Publishes the content to Facebook.

Workflow:

```text
Date Range
     │
     ▼
Get Guidance For Date
     │
     ▼
Create Facebook Post
     │
     ▼
Publish To Facebook Page
     │
     ▼
Next Day
```

---

## Application Flow

### Create Configuration

```csharp
var startup = new Startup();
```

The `Startup` class loads application settings such as:

- Facebook Page ID
- Page Access Token

---

### Configure Posting Period

```csharp
DateTime startDate =
    new DateTime(2023, 8, 9, 17, 0, 0);

DateTime endDate =
    new DateTime(2023, 12, 31, 17, 0, 0);
```

The application generates Facebook posts for every day within this date range.

---

### Initialize Facebook API

```csharp
FacebookApi api = new FacebookApi();
api.PageAccessToken =
    startup.ApiSettings.PageAccessToken;
```

The API client is configured using the Facebook Page Access Token.

---

### Process All Dates

```csharp
for (int i = 0;
     i <= (endDate - startDate).Days;
     i++)
{
    DateTime currentDay =
        startDate.AddDays(i);

    string guidanceForDay =
        FileReader.GuidanceForGivenDate(
            currentDay.Month,
            currentDay.Day
        );

    await api.PostMessage(
        startup.ApiSettings.FacebookPageId,
        guidanceForDay,
        currentDay
    );
}
```

For each day:

1. A date is generated.
2. The appropriate guidance text is loaded.
3. A Facebook post is created and published.

---

## Project Structure

```text
GuidanceFacebookAPI/
│
├── Program.cs
├── Startup.cs
│
├── Services/
│   ├── FacebookApi.cs
│   └── FileReader.cs
│
├── Configuration/
│   └── ApiSettings.cs
│
├── appsettings.json
│
└── Resources/
    └── GuidanceFiles
```

### Components

| Component | Purpose |
|-----------|---------|
| `Program.cs` | Application entry point |
| `Startup.cs` | Configuration loading |
| `FacebookApi.cs` | Facebook Graph API integration |
| `FileReader.cs` | Retrieves guidance content for a given date |
| `ApiSettings.cs` | API configuration model |
| `appsettings.json` | Application settings |

---

## Configuration

Store Facebook settings inside `appsettings.json`.

Example:

```json
{
  "ApiSettings": {
    "FacebookPageId": "YOUR_PAGE_ID",
    "PageAccessToken": "YOUR_ACCESS_TOKEN"
  }
}
```

### Required Configuration

| Setting | Description |
|----------|-------------|
| `FacebookPageId` | Target Facebook Page ID |
| `PageAccessToken` | Facebook Page Access Token |

---

## Requirements

- .NET 6.0 or newer
- Facebook Developer Account
- Facebook Page
- Facebook Page Access Token
- Permission to publish content to the page

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/guidance-facebook-auto-poster.git
```

Navigate to the project directory:

```bash
cd guidance-facebook-auto-poster
```

Restore dependencies:

```bash
dotnet restore
```

---

## Running the Application

Run the application using:

```bash
dotnet run
```

The application will automatically:

- iterate through the configured date range,
- load guidance content,
- publish posts to the configured Facebook page.

---

## Example

Suppose the guidance file contains:

```text
August 9:
Trust the process and stay patient.
```

The application will generate a Facebook post similar to:

```text
Trust the process and stay patient.
```

scheduled for:

```text
2023-08-09 17:00
```

---

## Error Handling Considerations

Potential issues include:

- Invalid Facebook access token
- Expired access token
- Missing guidance content for a specific date
- Facebook API rate limiting
- Network connectivity failures

Recommended improvements:

- Logging with Serilog
- Retry policies using Polly
- Validation of guidance files
- Detailed error reporting
- Token expiration monitoring

---

## Future Enhancements

Potential improvements include:

- Support for images and videos
- Multiple Facebook pages
- Automatic token refresh
- Post preview functionality
- Scheduling via cron jobs
- Database-backed content storage
- Content management web panel
- Support for additional social media platforms

### Possible Integrations

- Facebook Graph API
- Instagram Graph API
- X (Twitter) API
- LinkedIn API
- Azure Functions
- Hangfire

---

## Use Case

This application was designed to automate the publication of daily guidance messages on Facebook. Instead of manually creating hundreds of scheduled posts, the application generates and publishes content automatically over a specified period, saving time and ensuring consistent social media activity.

---

## License

This project is provided for educational and personal use. Modify and extend it according to your requirements.
