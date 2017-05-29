## Statuses

Libraries and samples have internal statuses, which help to show the records in particular tables. Also, they ensure a passed Quality Check or that all necessary fields have been filled in in the previous step in the workflow.

| Status code | Color                                            | Title                      |
|-------------|--------------------------------------------------|----------------------------|
| -2          | ![](http://placehold.it/15/ffc107/000000?text=+) | Quality check compromised  |
| -1          | ![](http://placehold.it/15/ef5350/000000?text=+) | Quality check failed       |
| 0           | ![](http://placehold.it/15/9e9e9e/000000?text=+) | Pending submission         |
| 1           | ![](http://placehold.it/15/8d6e63/000000?text=+) | Submission completed       |
| 2           | ![](http://placehold.it/15/66bb6a/000000?text=+) | Quality check approved     |
| 3           | ![](http://placehold.it/15/3f51b5/000000?text=+) | Library prepared           |
| 4           | ![](http://placehold.it/15/f48fb1/000000?text=+) | Library pooled             |
| 5           | ![](http://placehold.it/15/ba68c8/000000?text=+) | Sequencing                 |
| 6           | ![](http://placehold.it/15/009688/000000?text=+) | Completed                  |

## Workflow

### 1. Startpage

* Assign `status=0` to new libraries and samples.

### 2. Libraries/Samples

* Show libraries and samples with all statuses.
* Assign `status=1` if the Deep Sequencing Request has been uploaded by a user.

### 3. Incoming Libraries/Samples

* Show libraries and samples with `status=1`.
* Assign `status=2` if a library/sample has passed the _Quality Check_. Otherwise, assign `status=-1` and send a notification email to the user.

### 4. Index Generator

* Show libraries and samples with `status=1`.
* Create a `Pool` with selected libraries and samples.
* Show samples from the `Pool` in the `Library Preparation` table.
* Show libraries from the `Pool` in the `Pooling` table.

### 5. Library Preparation

* Show samples with `status=2`.
* Assign `status=3` if a sample has passed the _Quality Check_. Otherwise, assign `status=-1` and send a notification email to the user.
* Show the sample in the `Pooling` table.

### 6. Pooling

* Show libraries with `status=2` and samples with `status=3`.
* Assign `status=4` if a library/sample has passed the _Quality Check_. Otherwise, assign `status=-1` and send a notification email to the user.

### 7. Load Flowcell Window

* Show only those `Pools` whose _all_ libraries have `status=4`.
* Assign `status=5` if a `Pool` has been loaded on a `Flowcell`.

### 8. Load Flowcells

* Show only those lanes which have `status=5`.
* Assign `status=6` if a `Lane` is completed and hide it from the table.
* Hide `Requests` whose libraries/samples (at least, one) have reached `status=6` (for staff only).