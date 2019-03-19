## Add and configure service
1. Add and configure job transactable yml file to `marketplace_builder/transactable_types/` folder. Name it as `servicename_job.yml`

2. Add and configure service file `marketplace_builder/views/partials/job_wizard/services_json_string/`. Name it as `servicename.liquid`. Configure it according to: https://docs.google.com/spreadsheets/d/16Kb3HnhMauMsKC40zPh3RCpRSRbgOzM9wlp8mzyil2c/edit?ts=5b0e32b2#gid=829440734
* Documentation for this json file: TBA. 
3. Add and configure form file into `marketplace_builder/form_configurations/seeker/define_job/service/` folder Name it as: `servicename_form.liquid`
4. Add and configure needed specific custom partials in `marketplace_builder/views/partials/job_wizard/servicename/` folder
5. Create icon svg sprites .liquid file in `marketplace_builder/views/partials/job_wizard/svg_sprites`. Name it as `servicename_icons.liquid`

## Update configurations
1. Add service to user (provider) transactable `marketplace_builder/user_profile_types/provider.yml`
2. Register service as valid in `marketplace_builder/form_configurations/seeker/define_job/service/create_job_draft_form.liquid`
3. Add service into queries: 
* `marketplace_builder/graph_queries/current_user_services.graphql`
* `marketplace_builder/graph_queries/get_businesses.graphql` 
* `marketplace_builder/graph_queries/get_businesses_without_category.graphql`
* `marketplace_builder/graph_queries/get_provider_details.graphql`
4. Add service into `marketplace_builder/views/partials/onboarding/categories.liquid` this will be visible in provider's account profile `/provider/profile/services`
* add proper icon for new service that will be visible on provider's account profile services list. `images/icons/` Name it as `servicename-icon.svg`
* add proper main icon `marketplace_builder/assets/images/landing/category-icons/` Name it as `servicename.svg`
5. Add service into `marketplace_builder/views/partials/reports/categories.liquid`
6. Add service into `marketplace_builder/form_configurations/provider/onboarding/services.liquid`
7. Add service into `marketplace_builder/form_configurations/provider/profile/services.liquid`
8. Add specialists names by new category into `marketplace_builder/views/partials/shared/provider-category-constants.liquid`

## Add accreditations
1. Add and configure needed accreditations into: `marketplace_builder/views/partials/provider/profile/accreditations.liquid`
2. Create accreditation form in `marketplace_builder/form_configurations/provider/profile/accreditations/`
3. Add accreditation into graphql queries:
* `marketplace_builder/graph_queries/get_provider_accreditations.graphql`
* `marketplace_builder/graph_queries/get_provider_details.graphql`
* `marketplace_builder/graph_queries/get_provider_strength_factors.graphql`
4. Add accreditation into: `marketplace_builder/user_profile_types/provider.yml`

## Add search keywords
Add keywords for every sub category that need to be present in search.
Liquid file: `marketplace_builder/views/partials/seeker/search_keywords.liquid`

Keywords are listed here: 
https://docs.google.com/spreadsheets/d/1C8g4tCJNbrnEc4cBvA3MNsMDYJmxxXqS7A8weR7dRUA/edit#gid=1163743972

## Add landing pages configuration
1. Create landing page here: `marketplace_builder/views/pages/landing`. 
* Name it as: `servicename.liquid`
* Add proper icons to subcategories.

2. Add custom headers for every city in `marketplace_builder/views/partials/landing/_landing_headers.liquid`
* according to: https://docs.google.com/spreadsheets/d/1C8g4tCJNbrnEc4cBvA3MNsMDYJmxxXqS7A8weR7dRUA/edit#gid=1186934279
* add class in `marketplace-wedo/src/styles/components/_hero-header.scss` name it `.is-servicename-landing`, set proper background for landing page (backgrounds svg's: https://drive.google.com/drive/u/1/folders/1DcdYGuL1O8S5hL9EQAWCa0TFdUJR_QUB)

## Other
* add new services names into dialog content in `marketplace_builder/views/partials/landing/_provider_register_cta.liquid`

## Assets check-list
1. Icons for particular jobs / subservices
2. Main round icon with dark background (https://drive.google.com/drive/u/1/folders/1M8dNLDF0zWea4xwrcG3Fmlx1OuhkzctX)
3. Landing page background (https://drive.google.com/drive/u/1/folders/1DcdYGuL1O8S5hL9EQAWCa0TFdUJR_QUB)
4. Landing page icons for particular subservices (on round dark background)
5. Icon for provider service picker (https://drive.google.com/drive/u/1/folders/1Rt9lUeBBlZN-rnDEEc7EgOZR-VwEAXtl)
6. Icons for custom price modificators (dropdowns) (if needed for service) (https://drive.google.com/drive/u/1/folders/1AJ957PiBCQw4gKn1MjNWNPY3los90R1x)
7. Icons for all matchable main services for provider profile page (if not provider we can use icons from pt. 1)
