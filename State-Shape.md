```js
store = {
    session: {},
    noteBowls: { 
        noteBowlId: {
            ...noteBowlData,
            notes: {...normalizedNotes}
        },
        optionalOrderedList: []
    }
}
```


* All Notes without a NoteBowl will default to user's Main NoteBowl