![Planning](https://image.ibb.co/hf67JS/Planning.png)
![Backend](https://image.ibb.co/b7gUXn/Init_backend.png)
![Frontend](https://image.ibb.co/fk8yQ7/User_interface.png)
![Backend frontend integration](https://image.ibb.co/fqg7JS/back_front.png)
![Final](https://image.ibb.co/caESJS/final.png)

### For tracking daily you can use this markdown:

### Twaster project planning

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Planning of first tree weeks(Documentation ect.)
section Project Planning
Twitter api & git research     :done,  des1, 2018-02-15,2018-02-20
Design wiki pages              :done,  des2, after des1, 5h
Creating labels                :done,  des3, after des2, 10h
Opening first issues           :done,  des4, after des3, 10h
Determining milestones         :done,  des5, after des4, 1d
Requirements Elicitation       :done,  des6, after des5, 10d
Scedule the project            :done,  des7, after des6, 6d
```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Initial back-end of the project
section Backend
Create project structure                            :active, des8, 2018-03-11,2018-03-15
Create database structure                           :crit, des9, after des8, 3d
Perform basic search with a twitter api lib.        :des10, after des9, 3d
Detect earthquake related tweets                    :des11, after des10, 3d
Implement user login                                :des12, after des11, 3d
Implement location follow                           :des13, after des12, 4d
Notify users                                        :des14, after des13, 3d
```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title User interface
section Interface Implementation
Design index page                           :crit, des15, 2018-04-01,2018-04-03
Design login page                           :crit, des16, after des15, 3d
Design user creation page                   :des17, after des16, 3d
Design earthquake detection page            :des18, after des17, 3d
Design location follow page                 :des19, after des18, 3d
```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Back-end front-end integration and testing
section Testing and integration
Create a class for json parsing              :dest20, 2018-04-14,2018-04-17
Connect html pages with backend              :3d
Create unit tests and test everything        :4d
Implement error checks                       :4d
```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Final steps
section Last section
Refactor your code                           :dest 21, 2018-04-28,2018-05-06
Present Twaster                              :des21, 2018-05-07,2018-05-08
Sleep                                        :12h
```

