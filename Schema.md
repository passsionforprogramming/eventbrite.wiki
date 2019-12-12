# Database Schema
## Events
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| title  | string  | not null  |
| user_id  | integer  | not null  |
| category  | string  | optional  |
| type  | string  | optional  |
| organizer  | string  | optional  |
| start_time  | datetime  | not null  |
| end_time  | datetime  | not null  |
| display_start_time  | boolean  | not null  |
| display_end_time | boolean  | not null  |
| timezone  | timestamp with timezone  | not null  |
| image_url  | string  | optional  |
| description  | text  | optional  |
| published | boolean  | not null  |
| status | string  | not null  |
| sold | float  | not null  |
| gross | float  | not null  |

## Location
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| name  | text  | not null  |
| address  | text  | not null  |
| lat  | float  | optional  |
| lon  | float  | optional  |
| city  | string  | optional  |
| zip  | integer  | optional  |
| online  | boolean  | default: false  |
| To_be_announced  | boolean  | default: false  |
| event_id   | integer  | indexed key |


## Tags
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| name  | string  | not null  |
| event_id  | integer  | not null  |

## Videos
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| name  | string  | not null  |
| event_id  | integer  | not null  |

## Images
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| name  | string  | not null  |
| event_id  | integer  | not null  |

## Tickets
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| ticket_code  | uuid  | not null  |
| name  | string  | not null  |
| owner_id  | integer  | optional  |
| event_id  | integer  | not null  |
| donation  | boolean  | not null  |
| description  | text  | optional  |
| type  | string  | not null  |
| batch_id  | integer  | not null  |

## Batches
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| sale_start_time  | datetime  | not null  |
| sale_end_time  | datetime | not null  |
| visibility | string  | not null  |
| absorb_fees | boolean  | not null  |
| visibility | string  | not null  |
| quantity | integer  | not null  |
| min_num_tickets_sold | integer  | not null  |
| max_num_tickets_sold | integer  | not null  |
| sales_channel | string  | not null  |

## Likes
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| event_id  | string  | not null  |
| user_id  | integer  | not null  |

## Collections
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| name  | string  | not null  |
| user_id  | integer  | not null  |

## Favorited_Events
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| event_id  | integer  | not null  |
| collection_id  | integer  | not null  |

## Contacts
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| user_id  | integer  | not null  |
| contact_id  | integer  | not null  |

## Users
|    Column Name    | Data Type | Details | 
| ------------- | ------------- | ------------- |
| id   | integer  | not null, primary key  |
| user_id  | integer  | not null  |
| contact_id  | integer  | not null  |















