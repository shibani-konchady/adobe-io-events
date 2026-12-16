#### Filtering Events based on Data Criteria

If you want to filter the events you receive beyond the specific event types that can be selected, you can use
[Subscriber Defined Filtering](https://developer.adobe.com/events/docs/guides/subscriber_defined_filtering/)
to filter events based on their data.

> Subscriber Defined Filtering is currently only supported for the Lead
> Activity Data Stream and Marketo Observability Data Stream (MODS).
> Support for other Marketo Data Streams is planned.

##### Examples

###### Filtering for specific values on a field
For example, to filter for events with the Munchkin ID "078-ABC-123" (case-insensitive match):

```json
{
  "data.munchkinId": [
    {
      "equals-ignore-case": "078-ABC-123"
    }
  ]
}
```

###### Excluding instances
For example, to filter out events with specific Munchkin IDs

```json
{
  "data.munchkinId": [
    { 
      "anything-but": ["123-ABC-456"]
    }
  ]
}
```

###### Combining filters
For example, to only receive `Fill Out Form`
activities, or activities that are not on a specific lead partition (LADS-specific example):

```json
{
  "$or": [
    {
      "type": [
        "com.adobe.platform.marketo.activity.standard.filloutform"
      ]
    },
    {
      "data": {
        "Person": {
          "leadPartitionId": [
            {
              "anything-but": [5]
            }
          ]
        }
      }
    }
  ]
}
```


