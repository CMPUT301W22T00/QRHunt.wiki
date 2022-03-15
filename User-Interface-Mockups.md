# App Icon

![Final Minimal QRH](https://user-images.githubusercontent.com/64748874/153803310-3bf990cd-576d-45bb-afee-7dd4052741f0.png)

# UI Notes
- Download images to view in better quality
## Terminology

- _User_ - Refers to self (you - as a user of the app)

- _Player_ - Refers to other people that use the app

- _Owner_  - Refers to the entity that owns the infrastructure that the game runs on

## Differences in User vs. Player Interfaces
           
### User's (yours) QR Library:
- Only has the unique QR flags
- Has the sort by option

### User's (yours) QR Profile:
- Only has the unique QR flag (if applicable)

### Player's (other players from the user's (your) perspective) QR Library:
- Has the username at the top
- Has the unique QR flags
- Has the scanned (already by user (you)) QR flags

### Player's (other players from the user's (your) perspective) QR Profile:
- Has the scanned (already by user (you)) flag 

# User Interface (UI) Mockups - Labelled
![UI (Labelled)](https://user-images.githubusercontent.com/96447342/158312949-c1f74cf2-c5dd-4656-9da4-33d534ba1590.png)



# User Interface (UI) Mockups - No Labels
![UI (No Labels)](https://user-images.githubusercontent.com/96447342/158312967-0ada5fe7-d1f6-468d-b626-229008b88f44.png)



# User Interface (UI) Colour Scheme
![QRHunt Colour Scheme](https://user-images.githubusercontent.com/96447342/158090871-274d8c5e-3fd8-48ec-8a4c-233aae16d009.png)



# User Interface (UI) Icon & Item Details

## Main Screen

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_action_bar  | Black  | 0  | 70  | None  |     Missing

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_search  | Search Icon 2  | Main Off-White Blue (light)  | W: 43px H: 43px | 
| ic_pfp_light  | Face Icon 3  | Main Off-White Blue (light)  | W: 48px H: 47px |
| ic_button_camera  | -  | Main Off-White Blue (light)  | W: 79px H: 79px |



## Navigation Bottom-Sheet

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_nav_bar  | Black  | 0  | 80  | None  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_map  | Location On Icon 5  | Main Off-White Blue (light)  | W: 41px H: 41px |
| ic_button_dashboard  | Home Icon 1  | Main Off-White Blue (light)  | W: 4px H: 4px |
| ic_button_leaderboard  | Equalizer Icon 3  | Main Off-White Blue (light)  | W: 49px H: 49px |



## After Scan

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_fragment_bg  | Main Off-White Blue (light) | 8  | 100  | None  |
| rec_image_holder_bg  | White & Accent Lilac (light/midtone)  | 8  | 100  | None |
| rec_button_take_photo  | Main Off-White Blue (light)  | 10 | 48  | None |
| rec_caption  | Accent Grey/Blue (dark)  | 6  | 30  | None |    **To Be Removed**

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_location_on_dark  | Location On Icon 1  | Accent Grey/Blue (dark)  | W: 37px H: 37px |
| ic_button_location_off_dark  | Location Off Icon 1  | Accent Grey/Blue (dark)  | W: 37px H: 37px  |
| ic_flag_scanned  | None  | Gradient Blue Scanned (light/midtone) | TBD  |
| ic_flag_unique_scanned  | None  | Gradient Blue Unique Scanned (midtone/dark) | TBD  |
| ic_flag_unique  | None  | Gradient Blue Unique (light/dark) | TBD  |



## Leaderboard

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_list_item  | Main Off-White Blue (light)  | 10  | 100  | None  |
| rec_list_item_highlight  | Accent Blue (light)  | 10  | 100  | Opacity: 100% Angle: 50°  Distance: 5px Size: 5px |
| rec_button_rank  | Secondary Blue (dark)  | 10  | 100  | H: 100px W: 32px |
| rec_divider | Accent Blue (light)  | Size: 1pt  | 100  | H: 1px |
| rec_rank_panel_bg  | Main Blue (midtone)  | 18  | 75  | Opacity: 26% Angle: 90°  Distance: 5px Size: 10px  |
| rec_rank_panel_fg  | Main Blue (midtone)  | 20  | 100  | Opacity: 30% Angle: 90  Distance: 5px Size: 10px |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_pfp_dark  | Face Icon 15  | Black  | --  |
| ic_button_back | Keyboard Backspace Icon 7 | Main Off-White Blue (light) | W: 36px H: 36px |



## User/Player Profile

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_rank  | Main Blue (midtone)  | 6  | 100 | None |
| rec_divider_left | Main Off-White Blue (light)  | 0  | 10  | None  |
| rec_divider_right  | Secondary Blue (dark)  | 0 | 100  | None  |
| rec_codes_scanned  | Main Off-White Blue (light)  | L: 20 R: 6  | 100  | None  |
| rec_highest_unique | Secondary Blue (dark)  | L: 6 R: 20 | 100  | None  |
| rec_callout_bg  | Accent Grey/Blue (dark)  | 10  | 100  | None  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_settings_gear  | Settings Icon 9  | Main Off-White Blue (light)  | W: 40px H: 40px  |
| ic_pfp_light  | Face Icon 34  | Main Off-White Blue (light)  | W: 48px H: 47px |
| ic_button_generate_profile  | Qr Code Icon 12  | Main Off-White Blue (light)  | W: 60px H: 60px |
| ic_button_sort  | Sort Icon 4  | Main Off-White Blue (light)  | W: 44px H: 44px  |
| ic_image_gallery  | Image Icon 32  | Main Off-White Blue (light)  | W: 110px H: 110px  |
| ic_flag_scanned  | None  | Gradient Blue Scanned (light/midtone) | TBD  |
| ic_flag_unique_scanned  | None  | Gradient Blue Unique Scanned (midtone/dark) | TBD  |
| ic_flag_unique  | None  | Gradient Blue Unique (light/dark) | TBD  |



## QR Profile

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_frame_bg  | Main Off-White Blue (light)  | 8  | 25  | None  |
| rec_add_comment  | Accent Blue (light)  | 6  | 30  | None |
| rec_image_holder_bg  | White & Accent Lilac (light/midtone)  | 8  | 100  | None  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_back  | -  | -  | -  |
| ic_pfp_light | -  | - | -  |
| ic_button_visibility_on_light  | Visibility Icon 3  | Main Off-White Blue (light)  | W: 32px H: 32px  |
| ic_button_visibility_off_light  | Visibility Off Icon 3  | Main Off-White Blue (light)  | W: 32px H: 32px |
| ic_button_vert_dot  | More Vert Icon 2  | Main Off-White Blue (light) | W: 38px H: 38px |
| ic_button_send  | Send Icon 2  | Accent Grey (dark)  | W: 19px H: 19px |
| ic_image_holder  | Image placeholder 2  | White (fg) & Accent Lilac (light/midtone) (bg)  | W: 272px H: 319px  |
| ic_flag_scanned  | None  | Gradient Blue Scanned (light/midtone) | TBD  |
| ic_flag_unique_scanned  | None  | Gradient Blue Unique Scanned (midtone/dark) | TBD  |
| ic_flag_unique  | None  | Gradient Blue Unique (light/dark) | TBD  |



## Map

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_list_title_bg  | Main Off-White Blue (light)  | 8  | 75  | Opacity: 35% Angle: 90°  Distance: 5px Size: 5px  |
| rec_list_item_bg  | Main Off-White Blue (light)  | 8  | 90  | None  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_button_list  | List Icon 2  | Main Off-White Blue (light)  | W: 51px H: 51px |
| ic_pfp_light  | -  | -  | X: 1538px Y: 276px  W: 48px H: 47px  |
| ic_player_nav  | Navigation Icon 4  | Secondary Blue (dark) + Black Outline  | W: 39px H: 39px |
| ic_qr_pin  | Pin Drop Icon 3  | Black  | W: 41px H: 41px  |
| ic_button_recentre  | Location Searching Icon 5  | Main Off-White Blue (light)  | W: 62px H: 62px  |
| ic_qr_decor  | Qr Code 2 Icon 3  | Black  | W: 24px H: 24px  |
| ic_flag_scanned  | None  | Gradient Blue Scanned (light/midtone) | TBD  |
| ic_flag_unique_scanned  | None  | Gradient Blue Unique Scanned (midtone/dark) | TBD  |
| ic_flag_unique  | None  | Gradient Blue Unique (light/dark) | TBD  |


## Settings/Edit Profile

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| rec_fragment_edit_bg  | Main Off-White Blue (light)  | 6  | 100  | None  |
| rec_edit_field  | Accent Blue (light)  | 6  | 30 | None  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| ic_edit_profile_light  | Edit Icon 4  | Main Off-White Blue (light) | W: 24px H: 24px  |
| ic_edit_pfp  | Add A Photo Icon 4  | Main Off-White Blue (light)  | W: 24px H: 24px  |    To Be Removed
| ic_generate_qr  | Login Icon 4  | Main Off-White Blue (light)  | W: 24px H: 24px |
| ic_edit_profile_dark  | Edit Icon 4  | Secondary Blue (dark)  | W: 24px H: 24px  |
| ic_visibility_on_dark  | Visibility Icon 1  | Accent Grey/Blue (dark) | W: 24px H: 24px  |
| ic_visibility_off_dark  | Visibility Off Icon 1  | Accent Grey/Blue (dark)  | W: 24px H: 24px  |
| ic_contact  | People Alt Icon 1  | Accent Grey/Blue (dark)  | W: 24px H: 24px  |
| ic_button_delete  | Delete Outline Icon 1  | Main Red (Midtone)  | W: 24px H: 24px  |
| ic_social_facebook | None  | Black  | TBD  |
| ic_social_twitch   | None  | Black  | TBD  |
| ic_social_youtube  | None  | Black  | TBD  |
| ic_social_twitter  | None  | Black  | TBD  |
| ic_social_instagram | None  | Black  | TBD  |



## Template 

### _Rectangles_

| **Name**  | **Colour** | **Roundness (px)**  | **Opacity %** | **Drop Shadow** |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |

### _Icons_

| **Name**  | **Android Name** | **Colour**  | **Dimensions** |
| ------------- | ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  |

