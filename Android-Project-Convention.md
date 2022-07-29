# 1. Fundamental Rule

- Following Google Android Kotlin Coding Conventions and Kotlin style guide.

## 1.1. Android Studio 

- Use **ktlint**.

- Optimize imports and Reformat Code are required when it shows.

- Optimize imports (Command + Option + O) : delete all unused Imports in a class.

- Reformat Code (Command + Option + L) : refactor code convention and line seperation.

# 2. Resource Naming Convention

## 2.1. ID

- <WHAT>_<DESCRIPTION> is required for naming.

- `TextView` tv_
- `ImageView` iv_
- `EditText` et_
- `Button, ImageButton` btn_
- `Toolbar` tb_
- `ConstraintLayout` cl_
- `LinearLayout` ll_
- `BottomNavigationView` bnv_
- `Fragment` fr_
- `Menu` menu_

- custom views must have prefix "custom_".

## 2.2. Layout

- <WHAT>_<WHERE> is required.

- `Activity`	activity_
- `Fragment`	fragment_
- `Dialog`	dialog_
- `CustomView`	view_
- `Item`	item_

```
예시

SignInActivity.kt → activity_sign_in.xml

CustomCalendarView.kt → view_custom_calendar.xml
```

## 2.3. Drawable

- <WHAT>_<DESCRIPTION> is required.

- `Icon` ic_
- `Image` img_
- `Background` bg_
- `selector` selector_
- `Shape` `<shame>_<color>_<radius>_<value>`

```
example : ic_error.xml, rectangle_yellow_radius_20.xml
```

## 2.4. Menu

- menu_ is required.

## 2.5. Color

- adjective is coming before naming.

```
example: dark_red , light_red
```

## 2.6. String

- WHERE/WHAT_DESCRIPTION is required for naming.

- except when 'formatting string' is following format_<WHERE/WHAT>_<DESCRIPTION> format.

## 2.7. Style

- MaterialComponents.<Component>.

```
예시 : 
<style name="TextSubtitle1" parent="TextAppearance.MaterialComponents.Subtitle1">
        <item name="android:textColor">@color/shoppi_black_01</item>
</style>
```

# 3. Function Naming

- CRUD

```
Create - create<WHAT>
Read - return : get<WHAT>, : fetch<WHAT>
Update - update<WHAT>
Delete - delete<WHAT>
```

# 4. Variable Naming

- Boolean Type must have "is" or "has" for prefix.

- const value follows snake case.

# 5. Class, Interface Naming

- <CONTENT><TYPE>.

```
example : UserData, UserRepository, UserDataSource
```

