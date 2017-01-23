| Status code | Color                                            | Title                | Description |
|-------------|--------------------------------------------------|----------------------|-------------|
| -1          | ![](http://placehold.it/15/ef5350/000000?text=+) | Quality failed       |             |
| 0           | ![](http://placehold.it/15/9e9e9e/000000?text=+) | Pending submission   |             |
| 1           | ![](http://placehold.it/15/ffc107/000000?text=+) | Submission completed |             |
| 2           | ![](http://placehold.it/15/66bb6a/000000?text=+) | Quality approved     |             |
| 3           | ![](http://placehold.it/15/3f51b5/000000?text=+) | Library prepared     |             |
| 4           | ![](http://placehold.it/15/f48fb1/000000?text=+) | Library pooled       |             |
| 5           | ![](http://placehold.it/15/ba68c8/000000?text=+) | Sequencing           |             |

## Workflow

**1. Startpage**

Assign _status=0_ to the new libraries and samples.

**2. Libraries/Samples**

Show libraries and samples with all statuses. Assign _status=1_ if the Deep Sequencing Request has been uploaded by a user.

**3. Incoming Libraries/Samples**

Show libraries and samples with status=1. Assign _status=2_ if a library or a sample has passed Quality Check. Otherwise, assign _status=-1_ and send a notification email.

_To be completed..._
