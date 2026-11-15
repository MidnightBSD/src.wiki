# Nvidia GPUs
You can use the binary driver on amd64 platforms with these. This may change in future releases though.

This is not a complete list.

50 series cards need MidnightBSD 4.2 current and x11/nvidia-driver 580 from mports (as of Nov 2026). They are supported by that driver release but have not been tested by the project yet.

For low-power systems that just need basic video, we strongly recommend the GeForce GT 710 or the 1030.  

| series | card | recommended driver | status |
|--------|------|--------------------|--------|
| 50     | 5090 | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5080 | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5070ti | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5070 | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5060ti | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5060 | 580 (MidnightBSD 4.2 current) | untested |
| 50     | 5050 | 580 (MidnightBSD 4.2 current) | untested |
| 40     | 4090 | 545                | works  |
| 40     | 4080 | 545                | works  |
| 40     | 4070ti | 545                | works  |
| 40     | 4070 | 545                | works  |
| 40     | 4060ti | 545                | works  |
| 40     | 4060 | 545                | works  |
| 30     | 3090ti | 470 - 545          | works | 
| 30     | 3090 | 470 - 545          | works | 
| 30     | 3080 | 470 - 545          | works | 
| 30     | 3070 | 470 - 545          | works | 
| 30     | 3060 | 470 - 545          | works | 
| 30     | 3050 | 470 - 545          | works | 
| 20     | 2080ti | 470 - 545          | works | 
| 20     | 2080 super | 470 - 545          | works | 
| 20     | 2080 | 470 - 545          | works | 
| 20     | 2070 super | 470 - 545          | works | 
| 20     | 2070 | 470 - 545          | works | 
| 20     | 2060 super | 470 - 545          | works | 
| 20     | 2060 | 470 - 545          | works | 
| 16     | 1660 super | nvidia-driver 470 - 545          | works | 
| 16     | 1660 ti | nvidia-driver 470 - 545          | works | 
| 16     | 1650 super | nvidia-driver 470 - 545          | works | 
| 16     | 1650 | nvidia-driver 470 - 545          | works | 
| 16     | 1630 | nvidia-driver 525 - 545          | works | 
| 10     | 1080ti | nvidia-driver | works |
| 10     | 1080 | nvidia-driver | works | 
| 10     | 1070 | nvidia-driver | works |
| 10     | 1060 | nvidia-driver | works |
| 10     | 1050 | nvidia-driver | works |
| 10     | 1030 | nvidia-driver | works |
| 900    | 980ti  | 470 - 545| works |
| 900    | 980  | 470 - 545| works |
| 900    | 970  | 470 - 545| works |
| 900    | 960  | 470 - 545 | works | 
| 700    | GT 710 | nvidia-driver390 (470 or 390)  | works | 
| 600    | 690  | nvidia-driver390 (470 or 390) | works | 