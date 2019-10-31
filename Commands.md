- td l/list
- td l/list notes 1 (`td l notes (<task number>)` show all items with notes, or only of the given task)
- td a/add @work Do something work-related (td a <category> <task description>)
- td s/start 1 (td s <task number>)
- td p/pause 1 (td p <task number>)
- td p (pauses the currently started task)
- td f/finish 1 (td f <task number>)
- td f (finishes and archives the currently started task)
- td n/note 1 Something worthwhile to tell (td n <task number> <note description>)
- td d/del 1 (td d <task number or note number>)
- td e/edit 1 (td e <task number or note number>)


When listing tasks, they are always numbered from 1 to N.
The currently started task will also show all notes by default.
notes are numbered <task_number>.<note number>.