<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>ERRCODE</b></th>
    <th class="tg-yw4l"><b>SOLUTION</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">SelectCase.VerifyCaseItems(int-int-int)</td>
    <td class="tg-yw4l">Atleast one of the case items have got an invalid "type", Check your <b>case_items</b> table and make sure you haven't mispelled anything (Especially _ instead of .)</td>
  </tr>
<tr>
    <td class="tg-yw4l">fOpenCase.GetItemFromCase(int-int-int)</td>
    <td class="tg-yw4l">Check your items "chance" in the <b>case_items</b> table, if you have values like 0.0 edit it to 0.01 or 0.1</td>
  </tr>
<tr>
    <td class="tg-yw4l">fOpenCase.ProcessItem(int-int-int-int)</td>
    <td class="tg-yw4l">Make sure the module is running for that item type</td>
  </tr>
<tr>
    <td class="tg-yw4l">fProcessItem(int-int-char)</td>
    <td class="tg-yw4l">There is no module at all for that type, you forgot to load it, or its not even exist.</td>
  </tr>
<tr>
    <td class="tg-yw4l">CaseTrigger.Case_OnStartTouch(int-int-int-int-int)</td>
    <td class="tg-yw4l">Make sure you dont have any case with "id = 0" in the <b>case_cases</b> table</td>
  </tr>
<tr>
    <td class="tg-yw4l">fOpenCase.GetGrade(int-int-int-int)</td>
    <td class="tg-yw4l">Probably you have mispelled the item grade in the <b>case_items</b> table. Check your <b>case_grades</b> for the unique grade name and correct it. (Or the grade does not even exist)</td>
  </tr>
<tr>
    <td class="tg-yw4l">fOpenCase.ProcessItem.GetGrade(int-int-int-int)</td>
    <td class="tg-yw4l">The opened item haven't got a valid grade, check your database tables</td>
  </tr>
<tr>
    <td class="tg-yw4l">Case_DropEvent.GetRandomCase(int)</td>
    <td class="tg-yw4l">You haven't got any case in the database (Or even MySQL connection)</td>
  </tr>
<tr>
    <td class="tg-yw4l">Command_Drop.GetRandomCase(int)</td>
    <td class="tg-yw4l">You haven't got any case in the database (Or even MySQL connection)</td>
  </tr>
<tr>
    <td class="tg-yw4l">Command_Drop.GetRandomCasePlayer(int)</td>
    <td class="tg-yw4l">The randomly selected player is no longer connected to the server</td>
  </tr>
<tr>
    <td class="tg-yw4l">Pre_OpenCase.CaseOpenAnimation(int-int-char)</td>
    <td class="tg-yw4l">You've got open animations enabled but one of your cases haven't got model</td>
  </tr>
<tr>
    <td class="tg-yw4l">Pre_OpenCase.m_iItems(int)</td>
    <td class="tg-yw4l">The case haven't got any item</td>
  </tr>
<tr>
    <td class="tg-yw4l">Module.WeaponSkin.OnSkinOpened(char-int-float-int)</td>
    <td class="tg-yw4l">The opened item have got an invalid parameter in the value</td>
  </tr>
</table>