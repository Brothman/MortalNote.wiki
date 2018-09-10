Sample State

```
{
  entities: {
    session: {
      current_user: {
        user_email: 'frizzlefrazzle22@hotmail.com',
        id: 222,
        notebook_ids: [1, 22],
        note_ids: [4, 55, 77, 88, 99],
      },
    },
    notes: {
      1: {
        title: "Blast Off",
        content: .rtf;
        author_id: 7,
        notebook_id: 77,
        created: 'Wed June 13 2028 17:11:12 GMT-0500 (EST)',
        last_edited: 'Mon Dec 2 2030 00:05:55 GMT-0500 (EST)',
        images: ['jones.png', 'phones.png'],
        tag_ids: [1, 2, 33],
      }
      2: {
        title: "Get ready",
        content: .rtf,
        author_id: 7,
        notebook_id: 33,
        created: 'Mon Nov 15 2016 21:11:22 GMT-0500 (EST)',
        last_edited: 'Mon Jan 21 2018 11:01:54 GMT-0500 (EST)',
        images: ['blastoff.jpg'],
        tag_ids: [1, 11, 33],
      }
      23: {
        title: "Farewell my friend",
        content: .rtf,
        author_id: 7,
        notebook_id: 3,
        created: 'Tues Sep 27 2027 11:01:52 GMT-0500 (EST)',
        last_edited: 'Tues Aug 20 2033 03:02:37 GMT-0500 (EST)',
        images: ['violin.png', 'mountains.png']
        tag_ids: [1, 24, 33],
      }
    }
    notebooks: {
      1: {
        title: "Personal Collection",
        note_ids: [3, 33, 333],
        author_id: 7
      }
      37: {
        title: "Hidden Secret",
        note_ids: [1, 2],
        author_id: 7,
      },
    }
    errors: {
      login: {
        email: ["......."],
        password: ["........."],
      },
    }
    ui: {
      loading: false,
      fullpage_note: true,
      notebook_tab: false,
      tags_tab: false,
      richtext_tab: true
    },
  },
}