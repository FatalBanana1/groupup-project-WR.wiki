## Groupup Store Shape:

```js

store = {
  session: {},
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      },
      optionalOrderedList: [],
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
    },
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    // more info about the event
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      // venue with more information
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
      Members: [membersData],
      Attendees: [attendeeData],
    },
  },
};
```