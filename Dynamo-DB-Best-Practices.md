## Partition Consideration
- Each partition can contain max. of 3000 RCUs, 1000 WCUs and 10 GB
- Uses consistent Hashing for partitions
- **IMPORTANT** - Based on storage and Throughput needs increment to partition is automatic, but on scaling down, the partition numbers stay as is, thus distributing CUs equally, which may not be needed
- **Anti Pattern** - Considering increasing WCUs for a short term to migrate faster is a bad idea, as after migration the partitions continue thus reducing CUs per partition


## Key Design
- Partition keys and sort keys can only be of **Scalar Type** (String, Number or Binary)
- For uniform distribution consider partition key to be as diverse as possible. Sort keys do not influence partitions. This will reduce **Hotspots**
- Design indexes based on query patterns

## Cost Consideration
- Avoid Scans, filters as much as possible
- Prefer local secondary index ahead of global secondary index
- Prefer global secondary index ahead of a replica table
- If query rate is high on local secondary, change to global secondary
- Remember global secondary index creates duplicate data and additional need for allocation of RCU and WCU
- Max Item size is 400KB hence to reduce the amount returned, use shorter attribute names
- Separate Hot and Cold data to separate tables to avoid hotspots

## Sort & Filter
- To increase query efficiency design custom sort keys that can include multiple values that would otherwise be scattered across multiple fields. Example instead of leaving country, state, city in three different columns combine these all to one field such as Country#State#City thus making querying possible by using full or partial sort key text

## Limit Fetch

## Error Handling