# Technologies:
## Pyhon
## TomTom api:

### Example code:
    def tomtom(coordinates):

        # URL to the tomtom api
        apiURL = "https://api.tomtom.com/traffic/services/4/flowSegmentData/absolute/10"
        # apiKey
        apiKey = "4PUqim975O4HaVk292zznuwhgHboq7k4 "

        # [coordinates]
        lat, lon = coordinates

        tomtomURL = "%s/json?point=%s%%2C%s&unit=KMPH&key=%s" % (apiURL, lat, lon, apiKey)

        getData = urlopen(tomtomURL).read()
        jsonTomTomString = json.loads(getData)

        result = jsonTomTomString['flowSegmentData']

        return result

### Example json:
	"flowSegmentData": {
		"frc": "FRC3",
		"currentSpeed": 74,
		"freeFlowSpeed": 74,
		"currentTravelTime": 42,
		"freeFlowTravelTime": 42,
		"confidence": 0.9300000071525574,
		"roadClosure": false,
		"coordinates": {
		"coordinate": [
			{
			"latitude": 52.40606308516981,
			"longitude": 4.839773568917934
			},
			.....
			{
			"latitude": 52.410696500316845,
			"longitude": 4.829543624378772
			}
		]
		},
		"@version": "traffic-service 3.2.021"
	}
	}

	### Useful data:
		frc:
			Functional Road Class. This indicates the road type:
	
			FRC0: Motorway, freeway or other major road
			FRC1: Major road, less important than a motorway
			FRC2: Other major road
			FRC3: Secondary road
			FRC4: Local connecting road
			FRC5: Local road of high importance
			FRC6: Local road
	
		currentSpeed:
			The current average speed at the selected point, in the unit requested.
			This is calculated from the currentTravelTime and the length of the selected segment.
		freeFlowSpeed:
			The free flow speed expected under ideal conditions, expressed in the unit requested. This is related to the freeFlowTravelTime.
		roadClosure:
			This indicates if the road is closed to traffic or not.
			
## OpenStreetMaps api (overpass-api):
### Example code:
    def maxspeed(coordinates, radius):
        lat, lon = coordinates
        api = overpy.Overpass()

        # fetch all ways and nodes
        result = api.query("""
                way(around:""" + str(radius) + """,""" + str(lat) + """,""" + str(lon) + """) ["maxspeed"];
                    (._;>;);
                        out body;
                            """)
        results_list = []
        for way in result.ways:
            road = {}
            road["name"] = way.tags.get("name", "n/a")
            road["speed_limit"] = way.tags.get("maxspeed", "n/a")
            nodes = []
            for node in way.nodes:
                nodes.append((node.lat, node.lon))
            road["nodes"] = nodes
            results_list.append(road)

        data = json.dumps(result.ways[0].tags, default=lambda o: o.__dict__)
        with open('data.txt', 'w') as outfile:
            outfile.write(str(data))

        return results_list
    intersection = helper.get_intersection(
        "Straße der Nationen",
        "Carolastraße",
        "3600062594"
    )
### Example json:

	{
	{
	"cycleway": "track", 
	"highway": "secondary", 
	"lanes": "3", 
	"lanes:backward": "2", 
	"lanes:forward": "1", 
	"lcn_ref": "25", 
	"maxspeed": "25 mph", 
	"name": "Polk Street", 
	"surface": "asphalt", 
	"tiger:cfcc": "A41", 
	"tiger:county": 
	"San Francisco, CA", 
	"tiger:name_type": "St"
	}

	### Useful data:
		https://taginfo.openstreetmap.org/tags
		way.tags.highway:road_type
		https://wiki.openstreetmap.org/wiki/Key:highway
		way.tags.lanes / lanes:forward	
		https://wiki.openstreetmap.org/wiki/Key:lanes
		way.tags.surface
		https://wiki.openstreetmap.org/wiki/Key:surface
		way.tags.maxspeed
		https://wiki.openstreetmap.org/wiki/Key:maxspeed
		nodes.highway:'traffic_signals','turn_restrictions'
		https://wiki.openstreetmap.org/wiki/Key:highway