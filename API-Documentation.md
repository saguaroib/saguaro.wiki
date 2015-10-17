Saguaro's read-only, JSON API is still a work in progress. So far, here's the table of what the API generates:


| **Object** | **Value**                                | **Info**                    | **Example*                        |   |
|------------|------------------------------------------|-----------------------------|-----------------------------------|---|
| no         | INT, 1-999999999                         | Post Number                 | 4206969                           |   |
| name       | String                                   | Poster name                 | Anonymous                         |   |
| sub        | String                                   | Post Subject                | This is a subject                 |   |
| com        | String                                   | Post comment                | Hello saguaro                     |   |
| filename   | String                                   | Uploaded filename           | image.jpg                         |   |
| ext        | String, "*.jpg, .png, .gif, .webm, .pdf* | Image extention (if exists) | .gif                              |   |
| w          | Integer                                  | Image width (px)            | 100                               |   |
| h          | Integer                                  | Image height (px)           | 100                               |   |
| tn_w       | Integer                                  | Thumbnailed image width     | 250                               |   |
| tn_h       | Integer                                  | Thumnailed image height     | 250                               |   |
| tim        | Integer                                  |                             |                                   |   |
| time       | Integer                                  |                             |                                   |   |
| md5        | String                                   | Image MD5                   |                                   |   |
| fsize      | String                                   | Image file size (KB)        | 1024                              |   |
| resto      | Integer                                  | Post replying to            | 0 for Op, Op # for replies to ops |   |