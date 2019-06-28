## Topics
* [Get categories config](#get-categories-config)

***

## Get categories config
Get all categories and subcategories with labels

### Definition
**GET /api/v1/jobs/categories**

### Example Request
`$ curl https://wedo.co.nz/api/v1/jobs/categories

### Example response

```
[
  {
    "icon": "images/icons/icon-handyperson",
    "isActiveForSeeker": true,
    "value": "handyperson",
    "label": "Handyperson",
    "url": "/job/service/handyperson",
    "children": [
      {
        "label": "General help (by the hour)",
        "value": "handyperson_general_help",
        "icon": "images/job-categories/handyperson/icon-handyperson-general-help.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Rubbish Removal (cubic meters)",
        "value": "handyperson_rubbish_removal",
        "icon": "images/job-categories/handyperson/icon-handyperson-rubbish-removal.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Waterblasting",
        "value": "handyperson_waterblasting",
        "icon": "images/job-categories/handyperson/icon-handyperson-waterblasting.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Wall mount TV",
        "value": "handyperson_wall_mount_tv",
        "icon": "images/job-categories/handyperson/icon-handyperson-tv-mount.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Concrete laying",
        "value": "handyperson_concrete_laying",
        "icon": "images/job-categories/handyperson/icon-handyperson-concrete-laying.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Flat pack assembly",
        "value": "handyperson_flatpack_assembly",
        "icon": "images/job-categories/handyperson/icon-handyperson-flatpack.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Skirting, scotia, architraves",
        "value": "handyperson_skirting_scotia",
        "icon": "images/job-categories/handyperson/icon-handyperson-skirting-boards.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Fit/Adjust Locks, window &amp; door hardware",
        "value": "handyperson_lock_window_door",
        "icon": "images/job-categories/handyperson/icon-handyperson-door-hardware.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Patching holes - Walls &amp; ceilings",
        "value": "handyperson_patching_holes",
        "icon": "images/job-categories/handyperson/icon-handyperson-fill-holes.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Small tiling job",
        "value": "handyperson_small_tiling",
        "icon": "images/job-categories/handyperson/icon-handyperson-tiling.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Small painting job",
        "value": "handyperson_small_painting",
        "icon": "images/job-categories/handyperson/icon-handyperson-painting.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Shelving (up to 2m wide)",
        "value": "handyperson_shelving",
        "icon": "images/job-categories/handyperson/icon-handyperson-shelving.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Picture, mirror hanging",
        "value": "handyperson_picture_hanging",
        "icon": "images/job-categories/handyperson/icon-handyperson-picture-hanging.svg",
        "category_link": "/job/service/handyperson"
      },
      {
        "label": "Trim, fit &amp; adjust doors",
        "value": "handyperson_fit_doors",
        "icon": "images/job-categories/handyperson/icon-handyperson-trim-doors.svg",
        "category_link": "/job/service/handyperson"
      }
    ]
  },
  {
    "value": "building",
    "isActiveForSeeker": true
    ...
  },
  ...
]

```

***