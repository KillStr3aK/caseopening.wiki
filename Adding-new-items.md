<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>name</b></th>
    <th class="tg-yw4l"><b>uname</b></th>
    <th class="tg-yw4l"><b>type</b></th>
    <th class="tg-yw4l"><b>value</b></th>
    <th class="tg-yw4l"><b>case_id</b></th>
    <th class="tg-yw4l"><b>grade</b></th>
    <th class="tg-yw4l"><b>chance</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Appears in the roll, chat messages</td>
    <td class="tg-yw4l">Required for the plugin to identify the item somehow.</td>
    <td class="tg-yw4l">module type</td>
    <td class="tg-yw4l">Integer if the handler valuetype is true, string otherwise</td>
    <td class="tg-yw4l">Put the item into this case (<b>case_cases table</b>)</td>
    <td class="tg-yw4l">Grade name for the item (<b>case_cases grades</b>)</td>
    <td class="tg-yw4l">Chance in float, between 0.00000001-1.0</td>
  </tr>
</table>

Core modules for store: (As value for the "type" column)
* store.trail
* store.playerskin
* store.pet
* store.paintball
* store.hats
* store.aura
* store.grenadetrail
* store.grenadeskin
* store.lasersight
* store.tracer

If you want to create your own module, take a look there: https://github.com/KillStr3aK/caseopening/wiki/Creating-new-modules

### If you're want to put more store item, firstly edit your items.txt and add "unique_id" for EVERY item you want to use in the case (And hopefully you've got the module for the item) then add the item unique id to the item value

If its not clear for you, just check the default install values.