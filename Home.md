# Tracking
## Functionality
* Allow users to associate entries with a trip
* Each entry can be text+photo, text+video, review(text+photos)

## Schema
Common fields
* Type = [TaggedImage | Note | TaggedVideo | Review] 
* Location = Gps coordinates
* Timestamp

TaggedImage
* Image url

TaggedVideo
* Video url

Review:
No Content yet

## API
**URI**: PUT /{userId}>/trips/  
**Params**:  
reqType:
tripName:
**Response**:      
tripId:
**Notes**: 

**URI**: GET /{userId}>/trips/  
**Params**:  
reqType:
tripName:
**Response**:      
List of trips.  Each trip will have some summary.  
tripId:
**Notes**: 

## Syncing