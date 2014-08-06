Steps to edit phpBB3 to allow a bootstrap theme with integrated boostrap navbar.

1. Install proBoot BootStrap theme into phpBB3
   * Download the source files https://github.com/shibulijack/proBoot/tarball/master
   * Unzip the files to `/styles/proboot folder`
   * Login to phpBB Administration Control Panel
   * Click **Styles** Tab
   * Locate **proBoot** and click **install** link


2. Remove existing header:
   * Open `/forum/styles/proboot/template/overall_header.html`
   * Remove entire `headerbar` div, lines `100` - `210`

3. Replace existing header code with custom php:
   ```html
<!-- INCLUDEPHP ../navbar.php --><!-- PHP -->create_navbar();<!-- ENDPHP -->
   ```

3. Insert user control links:
   * Locate `<ul class="breadcrumb">`
   * Insert before `</ul>`
   ```html
<!-- IF not S_IS_BOT and S_USER_LOGGED_IN -->
<!-- IF S_DISPLAY_PM --> 
<li style="float:right;"><a href="{U_PRIVATEMSGS}"><i class="icon-envelope "></i> <span class="label label-important">{PRIVATE_MESSAGE_INFO}</span>
<!-- IF PRIVATE_MESSAGE_INFO_UNREAD -->, {PRIVATE_MESSAGE_INFO_UNREAD}<!-- ENDIF -->
</a></li>
<!-- ENDIF -->
<!-- IF S_DISPLAY_SEARCH --> 
<li style="float:right;"><a href="{U_SEARCH_SELF}"><i class="icon-file "></i> {L_SEARCH_SELF}</a></li>
<!-- ENDIF -->
<li style="float:right;" class="bb-ucp"><a href="{U_PROFILE}" title="{L_PROFILE}" accesskey="e"><i class="icon-wrench "></i> {L_PROFILE}</a></li>
<li style="float:right;" class="divider"></li>
<!-- ENDIF -->				
<li style="float:right;" class="bb-logout"><a href="{U_LOGIN_LOGOUT}" title="{L_LOGIN_LOGOUT}" accesskey="x"><i class="icon-minus-sign "></i> {L_LOGIN_LOGOUT}</a></li>
<!-- IF not S_USER_LOGGED_IN and S_REGISTER_ENABLED and not (S_SHOW_COPPA or S_REGISTRATION) -->
<li class="bb-register"><a href="{U_REGISTER}"><i class="icon-user "></i> {L_REGISTER}</a></li>
<!-- ENDIF -->
   ```