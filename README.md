# 3D Traceroute Visualizer

A Node.js web application that runs a network traceroute and plots public hops on an interactive 3D globe. The server enriches each IP address with city, country, and ISP information using MaxMind GeoLite2 databases.

## Features

- Trace a hostname or IP address from the web interface
- Display public network hops as points on a 3D globe
- Draw animated arcs between consecutive geographic locations
- Show hop number, IP address, city or region, country, and ISP on hover
- Support Linux, macOS, and Windows using the native traceroute command

## Requirements

- Node.js and npm
- A traceroute utility:
  - Linux: `traceroute`
  - macOS: `traceroute`
  - Windows: `tracert`
- MaxMind GeoLite2 database files:
  - `GeoLite2-City.mmdb`
  - `GeoLite2-ASN.mmdb`
- An internet connection for the globe libraries and Earth texture loaded from the unpkg CDN

## Installation

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/ro-lex404/tracert-tool.git
   cd tracert-tool
   ```

2. Install the Node.js dependencies:

   ```bash
   npm install
   ```

3. Create a `data` directory and add the MaxMind databases:

   ```bash
   mkdir data
   ```

   Download `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb` from your MaxMind account, then place both files in `data/`.

   ```text
   tracert-tool/
   ├── data/
   │   ├── GeoLite2-City.mmdb
   │   └── GeoLite2-ASN.mmdb
   ├── public/
   ├── server/
   └── package.json
   ```

## Running the Application

Start the server:

```bash
npm start
```

For automatic restarts while developing:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in a browser.

Enter a hostname such as `github.com` or an IP address such as `8.8.8.8`, then select **Trace Route**.

## How It Works

1. The browser sends a request to `/api/trace/:domain`.
2. The Express server starts the platform's native traceroute command.
3. Output is parsed for hop numbers and IP addresses.
4. Private, local-network addresses are excluded.
5. Public IPs are matched against the GeoLite2 City and ASN databases.
6. The server returns geographic points and arcs for the browser to render with `globe.gl`.

## API

### `GET /api/trace/:domain`

Runs a traceroute for a hostname or IP address and returns the points and arcs found.

Example:

```bash
curl http://localhost:3000/api/trace/github.com
```

Example response:

```json
{
  "points": [
    {
      "hopNumber": 3,
      "ip": "203.0.113.10",
      "lat": 37.7749,
      "lng": -122.4194,
      "city": "San Francisco",
      "country": "US",
      "isp": "Example ISP"
    }
  ],
  "arcs": []
}
```

## Platform Notes

- The server uses `traceroute -q 1 -w 1` on Linux and macOS, and `tracert -d -w 1000` on Windows.
- Traceroute availability, network policies, firewalls, and route privacy can produce incomplete results.
- Running the traceroute command may require elevated privileges on some systems.
- Private IP ranges are intentionally omitted from the globe visualization.
- Locations are database estimates and may not represent the exact physical path or endpoint.

## Project Structure

```text
public/index.html  - Browser interface and 3D globe rendering
server/app.js      - Express server, traceroute execution, parsing, and GeoIP lookup
data/              - Local GeoLite2 database files (not included in the repository)
```
