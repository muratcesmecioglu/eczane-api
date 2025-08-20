# Turkish Pharmacy Finder API - Usage Guide

A simple API to find pharmacy information by city and district in Turkey.

## API URL

```
https://merry-palmier-479206.netlify.app/.netlify/functions/lookup
```

## How to Use

### Basic Request Format

```
https://merry-palmier-479206.netlify.app/.netlify/functions/lookup?sehir={CITY}&ilce={DISTRICT}
```

Replace `{CITY}` and `{DISTRICT}` with actual Turkish city and district names.

### Parameters

- **sehir** (required): Turkish city name
- **ilce** (required): Turkish district name

### Examples

```
https://merry-palmier-479206.netlify.app/.netlify/functions/lookup?sehir=istanbul&ilce=adalar
https://merry-palmier-479206.netlify.app/.netlify/functions/lookup?sehir=ankara&ilce=çankaya
https://merry-palmier-479206.netlify.app/.netlify/functions/lookup?sehir=izmir&ilce=bornova
```

## What You Get Back

When successful, the API returns pharmacy information including:

- **Pharmacy name**
- **Phone number**
- **Address** 
- **GPS coordinates** (latitude/longitude)
- **Google Maps links** for:
  - Getting directions
  - Viewing location on map
  - Searching the area

### Sample Response

```json
{
  "success": true,
  "location": {
    "sehir": "istanbul",
    "ilce": "adalar",
    "id": 1103
  },
  "count": 4,
  "pharmacies": [
    {
      "name": "Burgazada Eczanesi",
      "phone": "0 (216) 381-21-12",
      "address": "Burgazada",
      "coordinates": {
        "latitude": 40.879987,
        "longitude": 29.069194
      },
      "maps": {
        "directions": "https://www.google.com/maps/dir/?api=1&destination=40.879987,29.069194",
        "view": "https://www.google.com/maps?q=40.879987,29.069194",
        "search": "https://www.google.com/maps/search/?api=1&query=40.879987,29.069194"
      }
    }
  ]
}
```

## Error Messages

### Missing Information
If you forget to include city or district:
```json
{
  "error": "Missing parameters",
  "message": "Both sehir (city) and ilce (district) parameters are required"
}
```

### Location Not Found
If the city/district combination doesn't exist:
```json
{
  "error": "Location not found",
  "message": "No pharmacy data found for xyz - abc"
}
```

### Service Temporarily Unavailable
If the pharmacy website is blocking requests:
```json
{
  "error": "Service temporarily unavailable",
  "message": "The pharmacy website is currently blocking requests. Please try again later."
}
```

## Popular Cities and Districts

### Istanbul
- adalar, bakırköy, beşiktaş, beyoğlu, kadıköy, kartal, pendik, üsküdar

### Ankara  
- altındağ, çankaya, keçiören, mamak, sincan, yenimahalle

### Izmir
- bornova, karşıyaka, konak, buca, çiğli, gaziemir

### Antalya
- muratpaşa, kepez, konyaaltı, aksu, manavgat, serik

## Important Notes

1. **Turkish Characters**: The API works with both Turkish and English characters
   - `İstanbul` and `istanbul` both work
   - `Çankaya` and `cankaya` both work

2. **Response Time**: Usually takes 2-5 seconds, maximum 25 seconds

3. **Coverage**: Supports 4,982 locations across Turkey

4. **Rate Limits**: Please don't make too many requests rapidly

## Google Maps Links Explained

Each pharmacy result includes three Google Maps links:

- **directions**: Opens Google Maps with step-by-step directions to the pharmacy
- **view**: Shows the pharmacy location on Google Maps  
- **search**: Searches for nearby places around the pharmacy coordinates

Simply click these links to open Google Maps in your browser or mobile app.

---

*For support or questions about specific locations, please verify the city and district spelling.* 
