| Start  | Size   | Usage                                      |
| :----- | :----- | :----------------------------------------- | 
| 0      | 8KB    | Unused, available for partition table etc. | 
| 8      | 24KB   | Initial SPL loader                         | 
| 32     | 512KB  | u-boot                                     | 
| 544    | 128KB  | environment                                | 
| 672    | 352KB  | reserved                                   | 
| 1024   | ...    | Free for partitions                        | 