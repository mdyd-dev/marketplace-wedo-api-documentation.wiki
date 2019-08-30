## Topics
* [Schema](#schema)
* [List jobs](#list-jobs)
* [Create a Job](#create-a-job)
* [Retrieve a Job](#retrieve-a-job)
* [Update a Job](#update-a-job)
* ?Delete a Job
* ?Seeker special fields
* [Provider special fields](#provider-special-fields)
* [Services special fields](#services-special-fields) TODO: split into separate pages
  * [architectdrafting](#architectdrafting)
  * [bricklaying](#bricklaying)
  * [building](#building)
  * [carpetcleaning](#carpetcleaning)
  * [carwashing](#carwashing)
  * [cleaning](#cleaning)
  * [concreting](#concreting)
  * [electrical](#electrical)
  * [flooring](#flooring)
  * [gardening](#gardening)
  * [gibplastering](#gibplastering)
  * [handyperson](#handyperson)
  * [housewashing](#housewashing)
  * [interiordesign](#interiordesign)
  * [locksmith](#locksmith)
  * [moving](#moving)
  * [painting](#painting)  
  * [plumbing](#plumbing)
  * [roofing](#roofing)
  * [tiling](#tiling)

***

## Schema
The schema defines all the fields that exist for a `job` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| current_payment_request_id  | `string` \| `null`  | |
| service_category  | `string`  | service category name, for example "Building" |
| service_category_id  | `string`  | service category id, allowed values: `architectdrafting`, `bricklaying`, `building`, `carpetcleaning`, `carwashing`, `cleaning`, `concreting`, `electrical`, `flooring`, `gardening`, `gibplastering`, `handyperson`, `housewashing`, `interiordesign`, `ithelp`, `landscaping`, `locksmith`, `moving`, `painting`, `plumbing`, `roofing`, `tiling`  |
| service_subcategory  | `string`  | service subcategory name, for example "Decking" |
| service_subcategory_id  | `string`  | service subcategory id |
| location  | `address`  | [`address`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/address) object |
| description  | `text`  | |
| status  | `string`  | _provide possible statuses_ |
| created_at  | `datetime`  | |
| closed_at  | `datetime`  | |
| withdrawn_at  | `datetime`  | |
| expired_at  | `datetime`  | |
| date_time_preference  | `string`  | |
| date_time_preference_specific_date  | `date`  | |
| date_time_description  | `string`  | |
| interested_businesses  | `integer`  | number of interested businesses (only when user is `seeker`)  |
| distance  | `integer`  | distance to seeker (only when user is `provider`)  |
| attachments | array of `files` | _provide file type format_ |
| promo_code  | `string` | promo code that seeker want to use with this job, entered during creation of this job |

Depending on `service_category` and `service_subcategory` there are available special fields by job service category: [Services special fields](#services-special-fields)

***

## List jobs (as Provider)
### Arguments 
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| search | Limit results to those matching a string. |
| status | `open` \| `closed` , default: `open` |

The order is by created_at DESC. 

### Definition

**GET /api/v1/jobs**

### Example Request
`$ curl https://wedo.co.nz/api/jobs?page=3&per_page=25`

### Example response
```
 ...
```

## List jobs (as Seeker)
### Arguments 
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| status | `open` \| `closed` , default: `open` |

### Definition

**GET /api/v1/jobs**

### Example Request
`$ curl https://wedo.co.nz/api/jobs/list?page=3&per_page=25`

### Example response
```
{"total_entries":1,"total_pages":1,"has_next_page":false,"has_previous_page":false,"results":[{"id":"5","slug":"7bff84","creator_id":"6","created_at":"2019-06-18T09:40:38.755Z","location":{"street":"Remuera Road","suburb":"Remuera","city":"Auckland"},"creator":null,"current_payment_request_id":null,"service_category":"carpetcleaning","status":"expired","awarded_at":null,"message_threads":[],"unseen_quotes":[]}]}
```
***

## Create a Job

### Arguments
| Name  | Description |
| --- | --- | 
| current_payment_request_id  | |
| service_category_id  | |
| service_subcategory_id  | |
| location  | _provide address type format_ |
| description  | |
| status  | _provide possible statuses_ |
| withdrawn_at  |  |
| date_time_preference  |  |
| date_time_preference_specific_date  | |
| date_time_description  |  |
| promo_code  |  |

Depending on `service_category` and `service_subcategory` there are available special fields by job service category: [Services special fields](#services-special-fields)

### Definition

**POST /api/v1/jobs**

### Example request

`$ curl -X POST https://wedo.co.nz/api/v1/jobs`

### Example response
```
{
  "job_id": 12
}
```

***

## Retrieve a Job

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the job |

### Definition

**GET /api/jobs/\<id\>**

### Example Request
`$ curl https://wedo-api.staging.oregon.platform-os.com/api/jobs/<id>`

### Example response
```
{
  "results": [
    {
      "id": "5",
      "properties": {
        "closed": true,
        "status": "expired",
        "selectors": [
          "carpet_cleaning_rooms",
          "carpet_cleaning_rugs",
          "furniture_cleaning"
        ],
        "expired_at": "2019-06-21T06:15:04.000Z",
        "large_rugs": 0,
        "dinning_chairs": 0,
        "service_category": "carpetcleaning",
        "define_job_when_at": "2019-06-18T09:41:19.000Z",
        "small_rugs_runners": 1,
        "date_time_preference": "specific",
        "large_rooms_hallways": 2,
        "standard_sized_rooms": 0,
        "carpet_cleaning_other": 0,
        "date_time_description": "any",
        "define_job_service_at": "2019-06-18T09:40:54.000Z",
        "define_job_summary_at": "2019-06-18T09:41:19.000Z",
        "define_job_location_at": "2019-06-18T09:41:14.000Z",
        "double_seat_couch_sofa": 0,
        "single_seat_couch_sofa": 0,
        "total_cost_estimate_to": 260,
        "triple_seat_couch_sofa": 1,
        "total_cost_estimate_from": 183
      },
      "created_at": "2019-06-18T09:40:38.755Z",
      "creator_id": "6",
      "closed": "true",
      "service_category": "carpetcleaning",
      "service_subcategory": null,
      "custom_address": {
        "address": "122 Remuera Road, Remuera, Auckland"
      },
      "gallery_items": [],
      "location": {
        "address": "122 Remuera Road, Remuera, Auckland",
        "street": "Remuera Road",
        "suburb": "Remuera",
        "city": "Auckland",
        "state": "Auckland",
        "lat": -36.8738338,
        "lng": 174.7838921
      },
      "moving_to_location": null,
      "creator": {
        "first_name": "Jane",
        "last_name": Doe,
        "email": "email@example.com",
        "id": "6",
        "slug": "jane",
        "default_profile": {
          "profile_photo": {
            "url": "https://s3.example.com/image.png"
          },
          "phone": null
        }
      }
    }
  ]
}
```

***

## Update a Job

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the job |
| current_payment_request_id  | |
| service_category_id  | |
| service_subcategory_id  | |
| location  | _provide address type format_ |
| description  | |
| status  | _provide possible statuses_ |
| withdrawn_at  |  |
| date_time_preference  |  |
| date_time_preference_specific_date  | |
| date_time_description  |  |

Depending on `service_category_id` and `service_subcategory_id` there are available special fields by job service category: [Services special fields](#services-special-fields)

### Definition

**PUT /api/v1/jobs/\<id\>**

### Example request

`$ curl -X PUT https://wedo.co.nz/api/v1/jobs/<id> -d '{"service_category_id":"handyperson"}'`

### Example response
```
{
  "job_id": 12
}
```

***

## Provider special fields

Fields that are present only for "requests as a provider"

| Field name  | Type | Description |
| --- | --- | --- |
| creator_id | `string` | Unique id for creator (seeker) of this job |

***

## Services special fields

Fields that are present only for particular services eg. handyperson, building

### architectdrafting
| Field name  | Type | Description |
| --- | --- | --- |
| concept_design | `boolean` |  |
| concept_resource_consent_plans | `boolean` |  |
| concept_consent_full_construction | `boolean` |  |
| 3d_modelling_visualisation | `boolean` |  |
| consent_planning_service | `boolean` |  |
| architectdrafting_other | `boolean` |  |

### bricklaying
| Field name  | Type | Description |
| --- | --- | --- |
| brick_block_walls_fencing | `boolean` |  |
| brick_block_retaining_walls | `boolean` |  |
| brick_paver_paving_pathways | `boolean` |  |
| block_foundations | `boolean` |  |
| brick_block_fireplaces | `boolean` |  |
| bricklaying_other | `boolean` |  |

### building
| Field name  | Type | Description |
| --- | --- | --- |
| decking_width | `float` |  |
| decking_length | `float` |  |
| decking_type | `string` | for example: `decking-type-1` [see all allowed values](#building-decking_type-allowed-values) |
| decking_state | `string` | for example: `decking-state-1` [see all allowed values](#building-decking_state-allowed-values) |
| decking_conditions | `boolean` |  |
| retaining_length | `float` |  |
| retaining_height_opt_1 | `boolean` |  |
| retaining_height_opt_2 | `boolean` |  |
| retaining_height_opt_3 | `boolean` |  |
| retaining_height_opt_4 | `boolean` |  |
| brick_block_fireplaces | `boolean` |  |
| fencing_length | `float` |  |
| fencing_height | `float` |  |
| fencing_finish | `string` | for example: `fencing-finish-1` [see all allowed values](#building-fencing_finish-allowed-values) |
| fencing_gates_opt_1 | `boolean` |  |
| fencing_gates_opt_2 | `boolean` |  |
| fencing_gates_opt_3 | `boolean` |  |
| fencing_is_automated | `boolean` |  |
| is_new_home | `boolean` |  |
| project_size | `float` |  |
| home_style_opt_1 | `boolean` |  |
| home_style_opt_2 | `boolean` |  |
| home_style_opt_3 | `boolean` |  |
| building_other | `boolean` |  |

#### building `decking_type` allowed values
| Value  | Description |
| --- | --- | 
| decking-type-1 | Pine |
| decking-type-2 | Kwilla |
| decking-type-3 | Vitex |
| decking-type-4 | Other Hardwood |
| decking-type-5 | Composit/engineered |
| decking-type-6 | Don't know no preference |

#### building `decking_state` allowed values
| Value  | Description |
| --- | --- | 
| decking-state-1 | New (Framing required) |
| decking-state-2 | Existing (new decking boards only) |


#### building `fencing_finish` allowed values
| Value  | Description |
| --- | --- | 
| fencing-finish-1 | Rough sawn pailings |
| fencing-finish-2 | Smooth pailings |
| fencing-finish-3 | Trellis |
| fencing-finish-4 | Other |
| fencing-finish-5 | Don`t know, no preference |
| fencing-finish-6 | Metal |

### carpetcleaning
| Field name  | Type | Description |
| --- | --- | --- |
| standard_sized_rooms | `integer` |  |
| large_rooms_hallways | `integer` |  |
| large_rugs | `integer` |  |
| small_rugs_runners | `integer` |  |
| dinning_chairs | `integer` |  |
| single_seat_couch_sofa | `integer` |  |
| double_seat_couch_sofa | `integer` |  |
| triple_seat_couch_sofa | `integer` |  |
| carpet_cleaning_other | `integer` |  |

### carwashing
| Field name  | Type | Description |
| --- | --- | --- |
| car_size_small | `boolean` |  |
| car_size_wagon | `boolean` |  |
| car_size_suv | `boolean` |  |
| exterior_vehicle_wash | `boolean` |  |
| mag_tyre_polish_and_shine | `boolean` |  |
| polish_exterior_trim | `boolean` |  |
| exterior_wax_polish | `boolean` |  |
| interior_vacuuming | `boolean` |  |
| interior_polish_and_glass_clean | `boolean` |  |
| access_to_power | `boolean` |  |
| access_to_water | `boolean` |  |

### cleaning
| Field name  | Type | Description |
| --- | --- | --- |
| frequency_string | `string` | for example: `cleaning-frequency-0-day` [see all allowed values](#cleaning-frequency_string-allowed-values) |
| frequency_repeat_every | `integer` |  |
| frequency_repeat_unit | `string` | just empty string - not used |
| house_size_small | `boolean` |  |
| house_size_medium | `boolean` |  |
| house_size_large | `boolean` |  |
| bed_making_and_changing | `integer` |  |
| carpet_shampoo | `integer` |  |
| blinds | `integer` |  |
| loundry | `boolean` |  |
| ironing | `boolean` |  |
| dishes | `boolean` |  |
| fridge | `boolean` |  |
| oven | `boolean` |  |
| walls_and_skirtings | `boolean` |  |
| garage | `boolean` |  |

#### cleaning `frequency_string` allowed values
| Value  | Description |
| --- | --- | 
| cleaning-frequency-0-day | One off |
| cleaning-frequency-1-week | Every week |
| cleaning-frequency-2-week | Every fortnight |
| cleaning-frequency-3-week | Every 3 weeks |

### concreting
| Field name  | Type | Description |
| --- | --- | --- |
| concrete_laying | `boolean` |  |
| concrete_repair | `boolean` |  |
| demolish_remove | `boolean` |  |
| concrete_clean | `boolean` |  |
| concreting_interior_windows | `boolean` |  |
| concrete_polish | `boolean` |  |
| concreting_other | `boolean` |  |


### electrical
| Field name  | Type | Description |
| --- | --- | --- |
| electrical_install_powerpoints | `integer` | |
| electrical_install_switches | `integer` | |
| electrical_install_lights | `integer` | |
| electrical_install_smoke_alarms | `integer` | |
| electrical_install_fuse_box | `boolean` | |
| electrical_install_garden_lightning | `integer` | |
| electrical_install_alarm_automation | `boolean` | |
| electrical_install_mains_connection | `boolean` | |
| electrical_install_antenna | `integer` | |
| electrical_install_phone_jack | `integer` | |
| electrical_install_inspection | `boolean` | |
| electrical_install_other | `boolean` | |
| electrical_install_fridge | `boolean` | |
| electrical_install_oven | `boolean` | |
| electrical_install_extractor | `boolean` | |
| electrical_install_washer | `boolean` | |
| electrical_install_heating | `boolean` | |
| electrical_install_other_appliance | `boolean` | |
| electrical_repair_powerpoints | `integer` | |
| electrical_repair_switches | `integer` | |
| electrical_repair_lights | `integer` | |
| electrical_repair_smoke_alarms | `integer` | |
| electrical_repair_fuse_box | `boolean` | |
| electrical_repair_garden_lightning | `integer` | |
| electrical_repair_alarm_automation | `boolean` | |
| electrical_repair_antenna | `integer` | |
| electrical_repair_phone_jack | `integer` | |
| electrical_repair_inspection | `boolean` | |
| electrical_repair_other | `boolean` | |
| electrical_repair_fridge | `boolean` | |
| electrical_repair_oven | `boolean` | |
| electrical_repair_extractor | `boolean` | |
| electrical_repair_washer | `boolean` | |
| electrical_repair_heating | `boolean` | |
| electrical_repair_other_appliance | `boolean` | |
| electrical_renovation_powerpoints | `integer` | |
| electrical_renovation_switches | `integer` | |
| electrical_renovation_lights | `integer` | |
| electrical_renovation_smoke_alarms | `integer` | |
| electrical_renovation_fuse_box | `boolean` | |
| electrical_renovation_garden_lightning | `integer` | |
| electrical_renovation_alarm_automation | `boolean` | |
| electrical_renovation_fridge | `boolean` | |
| electrical_renovation_oven | `boolean` | |
| electrical_renovation_extractor | `boolean` | |
| electrical_renovation_washer | `boolean` | |
| electrical_renovation_heating | `boolean` | |
| electrical_renovation_other_appliance | `boolean` | |
| electrical_new_build_powerpoints | `integer` | |
| electrical_new_build_switches | `integer` | |
| electrical_new_build_lights | `integer` | |
| electrical_new_build_smoke_alarms | `integer` | |
| electrical_new_build_fuse_box | `boolean` | |
| electrical_new_build_garden_lightning | `boolean` | |
| electrical_new_build_alarm_automation | `boolean` | |
| electrical_new_build_fridge | `boolean` | |
| electrical_new_build_oven | `boolean` | |
| electrical_new_build_extractor | `boolean` | |
| electrical_new_build_washer | `boolean` | |
| electrical_new_build_heating | `boolean` | |
| electrical_new_build_other_appliance | `boolean` | |
| electrical_appliance_fridge | `boolean` | |
| electrical_appliance_oven | `boolean` | |
| electrical_appliance_extractor | `boolean` | |
| electrical_appliance_washer | `boolean` | |
| electrical_appliance_heating | `boolean` | |
| electrical_appliance_other_appliance | `boolean` | |

### flooring
| Field name  | Type | Description |
| --- | --- | --- |
| carpet_laying | `boolean` | |
| timber_laying | `boolean` | |
| vinyl_or_linoleum_laying | `boolean` | |
| repair_patch | `boolean` | |
| flooring_other | `boolean` | |

### gardening
| Field name  | Type | Description |
| --- | --- | --- |
| lawn_mowing_size_small | `boolean` ||
| lawn_mowing_size_medium | `boolean` ||
| lawn_mowing_size_large | `boolean` ||
| lawn_mowing_size_x_large | `boolean` ||
| lawn_mowing_edging_clipped | `boolean` ||
| lawn_mowing_clippings_removed | `boolean` ||
| lawn_mowing_weed_spraying | `boolean` ||
| lawn_mowing_frequency_string | `string` | for example: `lawn-moving-frequency-0-day` [see all allowed values](#gardening-lawn_mowing_frequency_string-allowed-values) |
| lawn_mowing_frequency_repeat_every | `integer` | `null` - not used |
| lawn_mowing_frequency_repeat_unit | `string` | empty string - not used |
| hedge_trimming_height | `float` ||
| hedge_trimming_length | `float` ||
| hedge_trimming_sides | `string` | for example: `hedge-trimming-sides-1` [see all allowed values](#gardening-hedge_trimming_sides-allowed-values) |
| hedge_trimming_last_trimmed | `string` | for example: `hedge-trimming-date-1` [see all allowed values](#gardening-hedge_trimming_last_trimmed-allowed-values) |
| hedge_trimming_remove_greenwaste | `boolean` ||
| hedge_trimming_non_standard_shaping | `boolean` ||
| general_rose_prunning | `integer` ||
| general_shrub_prunning | `integer` ||
| general_small_tree_prunning | `integer` ||
| general_laying_weedmat | `integer` ||
| general_weeding | `integer` ||
| general_tree_planting | `integer` ||
| general_irrigation | `boolean` ||
| general_garden_labouring | `integer` ||
| lawn_laying_size_small | `boolean` ||
| lawn_laying_size_medium | `boolean` ||
| lawn_laying_size_large | `boolean` ||
| lawn_laying_size_x_large | `boolean` ||
| lawn_laying_lawn_laid | `string` | for example: `lawn-laying-way-1` [see all allowed values](#gardening-lawn_laying_lawn_laid-allowed-values) |
| lawn_laying_soil_condition | `string` | for example: `lawn-laying-soil-1` [see all allowed values](#gardening-lawn_laying_soil_condition-allowed-values) |
| lawn_repair_size_small | `boolean` ||
| lawn_repair_size_medium | `boolean` ||
| lawn_repair_size_large | `boolean` ||
| lawn_repair_size_x_large | `boolean` ||
| lawn_repair_weeding | `boolean` ||
| lawn_repair_over_seeding | `boolean` ||
| lawn_repair_aeration | `boolean` ||
| lawn_repair_insect_control | `boolean` ||
| lawn_repair_minor_grass | `boolean` ||
| lawn_repair_other | `boolean` ||
| arborist_weeding | `boolean` ||
| arborist_over_seeding | `boolean` ||
| arborist_aeration | `boolean` ||
| arborist_insect_control | `boolean` ||
| arborist_minor_grass | `boolean` ||
| arborist_other | `boolean` ||
| arborist_trees | array of [`arborist_tree`](#gardening-arborits_tree) ||

### gardening `arborits_tree`
| Field name  | Type | Description |
| --- | --- | --- |
| size_small | `boolean` ||
| size_medium | `boolean` ||
| size_large | `boolean` ||
| tree_option | `string` | for example: `remove-stump` [see all allowed values](#gardening-tree_option-allowed-values) |

#### gardening `tree_option` allowed values
| Value  | Description |
| --- | --- | 
| remove-stump | Remove stump |
| reduce-tree | Reduce/prune the tree |
| leave-stump | Remove the tree but leave the stump |
| remove-all | Remove the tree and the stump |

#### gardening `lawn_mowing_frequency_string` allowed values
| Value  | Description |
| --- | --- | 
| lawn-moving-frequency-0-day | One off |
| lawn-moving-frequency-1-week | Every week |
| lawn-moving-frequency-2-week | Every fortnight |
| lawn-moving-frequency-3-week | Every 3 weeks |

#### gardening `hedge_trimming_sides` allowed values
| Value  | Description |
| --- | --- | 
| hedge-trimming-sides-1 | One side only |
| hedge-trimming-sides-2 | Both sides |

#### gardening `hedge_trimming_last_trimmed` allowed values
| Value  | Description |
| --- | --- | 
| hedge-trimming-date-1 | Within the last 6 months |
| hedge-trimming-date-2 | Within the last 6–12 months |
| hedge-trimming-date-3 | More than 12 months ago |

#### gardening `lawn_laying_lawn_laid` allowed values
| Value  | Description |
| --- | --- | 
| lawn-laying-way-1 | Seed/sown |
| lawn-laying-way-2 | Hydro Sprayed seed |
| lawn-laying-way-3 | Ready Lawn rolled |
| lawn-laying-way-4 | I'm open to recommendations |

#### gardening `lawn_laying_soil_condition` allowed values
| Value  | Description |
| --- | --- | 
| lawn-laying-soil-1 | Current Level fine |
| lawn-laying-soil-2 | Need some leveling |
| lawn-laying-soil-3 | Needs significant levelling |

### gibplastering
| Field name  | Type | Description |
| --- | --- | --- |
| gib_stopping_plastering | `boolean` ||
| gib_board_supply_fix | `boolean` ||
| repair_patch | `boolean` ||
| gibplastering_other | `boolean` ||

### handyperson
| Field name  | Type | Description |
| --- | --- | --- |
| handyperson_general_help | `integer` ||
| handyperson_rubbish_removal | `integer` ||
| handyperson_waterblasting | `integer` ||
| handyperson_wall_mount_tv | `integer` ||
| handyperson_concrete_laying | `integer` ||
| handyperson_flatpack_assembly | `integer` ||
| handyperson_skirting_scotia | `integer` ||
| handyperson_lock_window_door | `integer` ||
| handyperson_patching_holes | `integer` ||
| handyperson_small_tiling | `integer` ||
| handyperson_small_painting | `integer` ||
| handyperson_shelving | `integer` ||
| handyperson_picture_hanging | `integer` ||
| handyperson_fit_doors | `integer` ||

### housewashing
| Field name  | Type | Description |
| --- | --- | --- |
| house_size_small | `boolean` ||
| house_size_medium | `boolean` ||
| house_size_large | `boolean` ||
| house_size_xlarge | `boolean` ||
| exterior_walls | `boolean` ||
| gutter | `boolean` ||
| roof | `boolean` ||
| diveway_path_washing | `integer` ||
| deck_washing | `integer` ||
| fence_washing | `integer` ||

### interiordesign
| Field name  | Type | Description |
| --- | --- | --- |
| accessories_art_lighting | `boolean` ||
| colour_palette | `boolean` ||
| furniture_and_fittings | `boolean` ||
| window_treatments | `boolean` ||
| layout_and_floor_plans | `boolean` ||
| interiordesign_other | `boolean` ||

### ithelp
| Field name  | Type | Description |
| --- | --- | --- |
| win_new_computer_setup | `boolean` ||
| win_test_diagnose_repair | `boolean` ||
| win_upgrade_storage_performance | `boolean` ||
| win_virus_removal | `boolean` ||
| win_setup_data_back_storage | `boolean` ||
| win_data_recovery | `boolean` ||
| win_disc_clean_up_performance_refresh | `boolean` ||
| win_email_or_other_software_setup_and_training | `boolean` ||
| win_printer_setup | `boolean` ||
| win_training_general_phone_based_support | `boolean` ||
| win_training_general_in_home_visit_support | `boolean` ||
| mac_new_computer_setup | `boolean` ||
| mac_test_diagnose_repair | `boolean` ||
| mac_upgrade_storage_performance | `boolean` ||
| mac_virus_removal | `boolean` ||
| mac_setup_data_back_storage | `boolean` ||
| mac_data_recovery | `boolean` ||
| mac_disc_clean_up_performance_refresh | `boolean` ||
| mac_email_or_other_software_setup_and_training | `boolean` ||
| mac_printer_setup | `boolean` ||
| mac_training_general_phone_based_support | `boolean` ||
| mac_training_general_in_home_visit_support | `boolean` ||
| wifi_optimise_existing_wifi_speed_range | `boolean` ||
| wifi_setup_new_internet_connection_and_wifi | `boolean` ||
| wifi_spark_wireless_broadband_installation | `boolean` ||
| tv_setup_tv_and_related_devices | `boolean` ||
| tv_setup_google_home_or_amazon_alexa | `boolean` ||
| tv_setup_tv_streaming_services_or_devices | `boolean` ||
| tv_other_home_automation_help | `boolean` ||
| mobile_screen_repair | `boolean` ||
| mobile_unlock_device | `boolean` ||
| mobile_other_physical_damage | `boolean` ||
| mobile_device_type | `text` ||
| urgent_service | `boolean` ||

### landscaping
| Field name  | Type | Description |
| --- | --- | --- |
| landscape_design | `boolean` ||
| paving_paths_concrete | `boolean` ||
| decks_fencing | `boolean` ||
| garden_bays | `boolean` ||
| water_features | `boolean` ||
| planting | `boolean` ||
| turf_grass | `boolean` ||
| irrigation_watering | `boolean` ||
| lighting | `boolean` ||
| landscaping_other | `boolean` ||

### locksmith
| Field name  | Type | Description |
| --- | --- | --- |
| unlock_car_excl_key_replacement | `boolean` ||
| unlock_car_incl_key_replacement | `boolean` ||
| replace_repair_car_lock | `integer` ||
| re_key_all_locks_to_single_key | `boolean` ||
| unlock_door_excl_key_replacement | `boolean` ||
| unlock_door_incl_key_replacement | `boolean` ||
| replace_repair_door_lock_non_digital | `integer` ||
| replace_repair_door_lock_digital | `integer` ||
| rekey_locks_to_single_key | `integer` ||
| unlock_cabinet_or_similar | `boolean` ||
| replace_repair_window_lock_latch | `integer` ||
| standard_alarm_systems | `integer` ||
| wireless_video_and_home_automation | `integer` ||
| repair_service_home_security_system | `boolean` ||
| install_standard_home_security_alarm | `boolean` ||
| install_video_automation_home_security_alarm | `boolean` ||
| door_window_sensors | `integer` ||
| camera_still_image | `integer` ||
| video_camera_internal | `integer` ||
| video_camera_external | `integer` ||
| other_sensors | `integer` ||
| digital_door_lock | `integer` ||
| digital_gate_lock_and_camera | `integer` ||
| urgent_service | `boolean` ||

### moving
| Field name  | Type | Description |
| --- | --- | --- |
| moving_distance | `integer` ||
| moving_to_location | `address` ||
| room | `integer` ||
| pool | `boolean` ||
| piano | `boolean` ||
| oversized_item | `integer` ||
| major_storage | `integer` ||
| major_pack_and_box | `boolean` ||
| major_unpack_and_setup | `boolean` ||
| major_packing_material | `boolean` ||
| major_insurance | `boolean` ||
| minor_storage | `integer` ||
| minor_pack_and_box | `boolean` ||
| minor_unpack_and_setup | `boolean` ||
| minor_packing_material | `boolean` ||
| minor_insurance | `boolean` ||
| box | `integer` ||
| large_item | `integer` ||
| x_large_item | `integer` ||

### painting
| Field name  | Type | Description |
| --- | --- | --- |
| interior_existing_paint_condition | `string` | for example: `interior-1` [see all allowed values](#painting-interior_existing_paint_condition-allowed-values) |
| rooms_to_paint | array of `room_to_paint` ||
| exterior_joinery | `boolean` ||
| exterior_small_house | `boolean` ||
| exterior_medium_house | `boolean` ||
| exterior_large_house | `boolean` ||
| exterior_single_level | `boolean` ||
| exterior_double_level | `boolean` ||
| exterior_multiple_level | `boolean` ||
| exterior_existing_paint_condition | `string` | for example: `exterior-1` [see all allowed values](#painting-exterior_existing_paint_condition-allowed-values) |
| fence_average_height | `float` ||
| fence_length | `integer` ||
| fence_sides | `string` | for example: `fence-sides-1` [see all allowed values](#painting-fence_sides-allowed-values) |
| fence_type_wood | `boolean` ||
| fence_type_double_level | `boolean` ||
| fence_type_metal | `boolean` ||
| fence_type_other | `boolean` ||
| fence_existing_paint_condition | `string` | for example: `fence-surface-1` [see all allowed values](#painting-fence_existing_paint_condition-allowed-values) |
| roof_small_house | `boolean` ||
| roof_medium_house | `boolean` ||
| roof_large_house | `boolean` ||
| roof_type_iron | `boolean` ||
| roof_type_concrete | `boolean` ||
| roof_type_metal | `boolean` ||
| roof_type_other | `boolean` ||

### painting `room_to_paint`
| Field name  | Type | Description |
| --- | --- | --- |
| size_small | `boolean` ||
| size_medium | `boolean` ||
| size_large | `boolean` ||
| walls | `boolean` ||
| ceilings | `boolean` ||
| trim | `boolean` ||
| joinery | `boolean` ||

#### painting `interior_existing_paint_condition` allowed values
| Value  | Description |
| --- | --- | 
| interior-1 | New (unpainted) |
| interior-2 | Existing paint (good condition) |
| interior-3 | Existing paint (poor condition) |
| interior-4 | Other (incl. wallpaper) |

#### painting `exterior_existing_paint_condition` allowed values
| Value  | Description |
| --- | --- | 
| exterior-1 | New (unpainted) |
| exterior-2 | Existing paint (good condition) |
| exterior-3 | Existing paint (poor condition) |

#### painting `fence_sides` allowed values
| Value  | Description |
| --- | --- | 
| fence-sides-1 | One side only |
| fence-sides-2 | Both sides |

#### painting `fence_existing_paint_condition` allowed values
| Value  | Description |
| --- | --- | 
| fence-surface-1 | New (unpainted) |
| fence-surface-2 | Existing paint (good condition) |
| fence-surface-3 | Existing paint (poor condition) |

### plumbing
| Field name  | Type | Description |
| --- | --- | --- |
| plumbing_install_taps | `integer` ||
| plumbing_install_vanity | `integer` ||
| plumbing_install_water_filter | `integer` ||
| plumbing_install_bath | `integer` ||
| plumbing_install_shower | `integer` ||
| plumbing_install_toilet | `integer` ||
| plumbing_install_whole_home_water_filtration | `boolean` ||
| plumbing_install_gutters_and_downpipes | `integer` ||
| plumbing_install_hot_water_system_electric | `boolean` ||
| plumbing_install_hot_water_system | `boolean` ||
| plumbing_install_hot_water_system_has_gas | `boolean` ||
| plumbing_install_other | `boolean` ||
| plumbing_install_washing_machine | `boolean` ||
| plumbing_install_washing_machine_has_gas | `boolean` ||
| plumbing_install_fridge | `boolean` ||
| plumbing_install_fridge_has_gas | `boolean` ||
| plumbing_install_dishwasher | `boolean` ||
| plumbing_install_dishwasher_has_gas | `boolean` ||
| plumbing_install_gas_stove | `boolean` ||
| plumbing_install_gas_stove_has_gas | `boolean` ||
| plumbing_install_gas_heater | `boolean` ||
| plumbing_install_gas_heater_has_gas | `boolean` ||
| plumbing_install_insinkerator | `boolean` ||
| plumbing_install_insinkerator_has_gas | `boolean` ||
| plumbing_repair_taps | `integer` ||
| plumbing_repair_vanity | `integer` ||
| plumbing_repair_water_filter | `integer` ||
| plumbing_repair_bath | `integer` ||
| plumbing_repair_shower | `integer` ||
| plumbing_repair_toilet | `integer` ||
| plumbing_repair_whole_home_water_filtration | `boolean` ||
| plumbing_repair_gutters_and_downpipes | `integer` ||
| plumbing_repair_hot_water_system_electric | `boolean` ||
| plumbing_repair_hot_water_system | `boolean` ||
| plumbing_repair_hot_water_system_has_gas | `boolean` ||
| plumbing_repair_other | `boolean` ||
| plumbing_repair_washing_machine | `boolean` ||
| plumbing_repair_washing_machine_has_gas | `boolean` ||
| plumbing_repair_fridge | `boolean` ||
| plumbing_repair_fridge_has_gas | `boolean` ||
| plumbing_repair_dishwasher | `boolean` ||
| plumbing_repair_dishwasher_has_gas | `boolean` ||
| plumbing_repair_gas_stove | `boolean` ||
| plumbing_repair_gas_stove_has_gas | `boolean` ||
| plumbing_repair_gas_heater | `boolean` ||
| plumbing_repair_gas_heater_has_gas | `boolean` ||
| plumbing_repair_insinkerator | `boolean` ||
| plumbing_repair_insinkerator_has_gas | `boolean` ||

### roofing
| Field name  | Type | Description |
| --- | --- | --- |
| new_small_house | `boolean` ||
| new_medium_house | `boolean` ||
| new_large_house | `boolean` ||
| new_single_level_home | `boolean` ||
| new_two_story_home | `boolean` ||
| new_three_or_more_story_home | `boolean` ||
| new_iron | `boolean` ||
| new_concrete_tiles | `boolean` ||
| new_metal_tiles | `boolean` ||
| new_other | `boolean` ||
| re_small_house | `boolean` ||
| re_medium_house | `boolean` ||
| re_large_house | `boolean` ||
| re_single_level_home | `boolean` ||
| re_two_story_home | `boolean` ||
| re_three_or_more_story_home | `boolean` ||
| demolition_removal_costs | `boolean` ||
| re_iron | `boolean` ||
| re_concrete_tiles | `boolean` ||
| re_metal_tiles | `boolean` ||
| re_other | `boolean` ||
| repair_moss_treatment | `boolean` ||
| repair_roof_coating | `boolean` ||
| repair_plus_scaffold_costs | `boolean` ||
| repair_iron | `boolean` ||
| repair_concrete_tiles | `boolean` ||
| repair_metal_tiles | `boolean` ||
| repair_other | `boolean` ||

### tiling
| Field name  | Type | Description |
| --- | --- | --- |
| areas_to_tile | array of `area_to_tile` ||

### tiling `area_to_tile`
| Field name  | Type | Description |
| --- | --- | --- |
| tile_surface_area | `float` ||
| tile_size_small | `boolean` ||
| tile_size_medium | `boolean` ||
| tile_size_large | `boolean` ||
| tile_mosaic | `boolean` ||
| tile_unique | `boolean` ||
| re_grouting_existing | `boolean` ||
| sealing_existing | `boolean` ||
| tiling_other | `boolean` ||
| tile_waterproofing | `boolean` ||