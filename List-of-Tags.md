# List of Tags

## Lanes and Directionality

### Directionality
- oneway = yes
### Lane Count
- lanes = *
### Lane Direction
- lanes:forward = *
- lanes:backward = *
### Narrow Roads
- lanes = 1
- lanes:both_ways = 1
### Parking Aisle
- highway = service
- service = parking_aisle
### Turn Lanes
- turn:lanes = * | *
- Note: for ways that have painted road markings allowing them to go two directions, separate the value with a semicolon (i.e. turn:lanes = none|through|through|through;slight_right)
### Split/Merge Lane Count
- turn:lanes:backward = * | *
- turn:lanes:forward = *|*
### Center Left Turn Lanes
- turn:lanes:both_ways = left
### Slip Roads
- highway = *_link
- Note: most often accompanied by turn:lanes = merge_to_left tag.

## Bike Lanes and Parking Lanes
### Parking Lanes
- parking:lane:both = *
- parking:lane:right = *
- parking:lane:left = *
### Type of cycleway
- cycleway = lane
- cycleway = track
### Shared cycle lane
- cycleway = shared_lane
- cycleway:right = shared_lane
- cycleway:left = shared_lane
### Shared cycle, and bus lanes
- cycleway = shared_busway
### Advanced stop lanes
- cycleway = asl
### Designated cycle lanes
- bicycle:lanes = *
- bicycle:lanes:forward = * | * | *
-bicycle:lanes:backward = * | * | *
### Cycle Lanes on Bidirectional Roads
- cycleway:right = lane
- cycleway:right:oneway = no
### Cycle Lanes on One-Way Roads
- oneway = yes
- oneway:bicycle = *
- cycleway:right = *
- cycleway:left = *
- cycleway:right:oneway = *
### Cycle Tracks
- cycleway = track
- cycleway:right = track
- cycleway:right:oneway = *
- oneway:bicycle = *
- oneway = *

## Traffic Control Elements
### Crossings
- highway = crossing
- crossing = *
### Stop Signs
- highway = stop
- traffic_sign = stop
- stop = *
- direction = *
### Yield Signs
- highway = give_way
### Traffic Calming
- traffic_calming = *
### Sloped Curb
- kerb = lowered
### Traffic Signal
- highway = traffic_signal
- traffic_signals:direction = *
### Turn Restrictions
- type = restriction
- restriction = no_right_turn 
- restriction = no_left_turn
- restriction = no_u_turn
- restriction = no_straight_on
- restriction = only_right_turn
- restriction = only_left_turn
- restriction = only_straight_on
### Exits & Destinations
### Node Tags
- highway = motorway_junction
- ref = *
- noref = yes
### Way Tags
- highway = *_link
- oneway = yes
- oneway = no 
- Note: Explicitly used when a link road is bi-directional
- junction:ref = *
- destination = *
- destination:street = *
- destination:street:to = *
- destination:ref = *
- destination:ref:to = *





