# Oracle APEX: Pass Apex_item Editable Values to Another Modal Page from Classic Report 
This guide demonstrates how to pass values from a classic report to another page using APEX items and JavaScript.
## Prerequisites
- Oracle APEX 19.1 or higher
- Classic report region with editable fields
- Target page with items to receive the values
## IMPLEMENTATION STEPS
### Step 1: Configure Classic Report Query
Modify your classic report query to include APEX items:

```sql
SELECT rownum, A.BATCH_ID, A.BATCH_NO, A.BATCH_DATE, A.BOM_ID, F.BOM_NO, A.LINE_ID, D.LAYER_3_DESC LINE_NAME, A.PO_ORDER_ID, C.PO_ORDER_NO,
C.PARTY_PO_NO, A.JOB_NO, A.PRODUCT_ID, PROD_NAME, A.UNIT_ID, TRIM(UNIT_NAME) UNIT_NAME, A.BATCH_QTY, B.SL_NO, B.PROCESS_ID,
G.PROCESS_NAME, B.SUB_PRODUCTION_QTY, NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0) REMAINING_QTY, B.ACT_OUTPUT, B.WASTAGE_QTY,

APEX_ITEM.TEXT(
    p_idx => 1,
    p_value => NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0),
    p_attributes => 'id="BATCH_QTY' || rownum || '"  data-slno="' || rownum || '"'
  ) AS REQ_PROD_QTY,

APEX_ITEM.TEXT(
    p_idx => 2,
    p_value => NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0),
    p_attributes => 'id="OUTPUT_QTY' || rownum|| '"  data-slno="' || rownum || '"'
  )||APEX_ITEM.HIDDEN(
    p_idx   => 3,
    p_value => A.LINE_ID,
    p_attributes => 'id="LINE_ID' || rownum || '" data-row="' || rownum || '"'
) ||APEX_ITEM.HIDDEN(
    p_idx   => 4,
    p_value => A.PO_ORDER_ID,
    p_attributes => 'id="PO_ORDER_ID' || rownum || '" data-row="' || rownum || '"'
) ||APEX_ITEM.HIDDEN(
    p_idx   => 5,
    p_value => A.JOB_NO,
    p_attributes => 'id="JOB_NO' || rownum || '" data-row="' || rownum || '"'
) ||APEX_ITEM.HIDDEN(
    p_idx   => 6,
    p_value => A.BATCH_ID,
    p_attributes => 'id="BATCH_ID' || rownum || '" data-row="' || rownum || '"'
) ||APEX_ITEM.HIDDEN(
    p_idx   => 7,
    p_value =>  B.PROCESS_ID,
    p_attributes => 'id="PROCESS_ID' || rownum || '" data-row="' || rownum || '"'
) AS PROC_OUTPUT_QTY,
  

--  '<button class="btn-pass" type="button">Send</button>' AS BTN,
-- '<span class="prod_qty_display"></span>' AS PROD_QNTY_DISPLAY,
-- :P266_PROD_QNTY_HIDDEN QNTY_DISPLAY,
CASE WHEN NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0) > 0 THEN '<b style="color: #AF1740">Process Pending</b>' ELSE '<b style="color: #0EA293">Process Done</b>' END PROCESS_STATUS,

CASE WHEN NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0) > 0 THEN '<a href="#" class="update-link" data-slno="' || rownum|| '" data-lineid="' || A.LINE_ID || '" data-batchid="' || A.BATCH_ID|| '">PROCESS</a>' ELSE NULL END PROCESS_BUTTON_NEW
--CASE WHEN NVL(A.BATCH_QTY,0) - NVL(B.SUB_PRODUCTION_QTY,0) > 0 THEN '<button type="button" class="PROCESS_BUTTON">PROCESS</button>' ELSE NULL END PROCESS_BUTTON
 
FROM BATCH_PROCESS_MST A, 
    (
    SELECT A.BATCH_ID, B.SL_NO, B.PROCESS_ID, SUM(SUB_PRODUCTION_QTY) SUB_PRODUCTION_QTY, SUM(ACT_OUTPUT) ACT_OUTPUT, SUM(WASTAGE_QTY) WASTAGE_QTY
    FROM BATCH_PROCESS_MST A, BATCH_WISE_PROCESS B
    WHERE A.BATCH_ID        =B.BATCH_ID
    GROUP BY A.BATCH_ID, B.SL_NO, B.PROCESS_ID
    ) B, PO_ORDER_MST C, DEPT_VIEW D, PRODUCT_DETAIL E, BOM_MASTER F, BOM_PROCESS G, MSR_UNIT H, PLANT_WISE_USER I
WHERE A.BATCH_ID        =B.BATCH_ID
AND   A.PO_ORDER_ID     =C.PO_ORDER_ID
AND   A.LINE_ID         =D.DEPT_ID
AND   A.PRODUCT_ID      =E.PRODUCT_ID
AND   A.BOM_ID          =F.BOM_ID
AND   B.PROCESS_ID      =G.PROCESS_ID
AND   A.UNIT_ID         =H.UNIT_ID
AND   A.LINE_ID         =I.DEPT_ID
AND   I.EMP_ID          =:APP_USER
AND   A.LINE_ID         =NVL(:P266_PRODUCTION_LINE, A.LINE_ID)
AND   A.PO_ORDER_ID     =NVL(:P266_PARTY_PO, A.PO_ORDER_ID)
AND   A.JOB_NO          =NVL(:P266_JOB_NO, A.JOB_NO)
AND   A.BATCH_DATE      BETWEEN :P266_FROM_DATE AND :P266_TO_DATE
ORDER BY PO_ORDER_ID, JOB_NO, BATCH_ID, B.SL_NO ASC

```


## Step 2: Create Ajax Collback and give it a name 'SET_VALUE_GET_URL'
### Add this Process to Ajax Collback:

//apex_iten Edited Value set another Modal page


```Ajax Collback process

DECLARE
  l_url VARCHAR2(4000);
BEGIN
  -- Generate the URL for page 265 using both values
  l_url := APEX_UTIL.PREPARE_URL(
    p_url => 'f?p=' || :APP_ID || ':265:' || :APP_SESSION || 
             '::NO::P265_ACT_BATCH_QTY,P265_ACT_OUTPUT,P265_PRODUCTION_LINE,P265_PARTY_PO,P265_JOB_NO,P265_BATCH_NO,P265_BOM_PROCESS:' || APEX_APPLICATION.G_X01 || ',' || APEX_APPLICATION.G_X02 || ',' || APEX_APPLICATION.G_X03 || ',' || APEX_APPLICATION.G_X04 || ',' || APEX_APPLICATION.G_X05 || ',' || APEX_APPLICATION.G_X06|| ',' || APEX_APPLICATION.G_X07,
    p_checksum_type => 'SESSION'
  );
  
  -- Return the URL as JSON
  htp.p('{"url":"' || l_url || '"}');
EXCEPTION
  WHEN OTHERS THEN
    htp.p('{"error":"' || SQLERRM || '"}');
END;

```


## Step 3: JavaScript Code
### Add this JavaScript to the page's Function and Global Variable Declaration section:

//apex_iten Edited Value set another Modal page


```JavaScript

$(document).ready(function () {
  // Handle click event on the update links
  $(document).on('click', '.update-link', function (e) {
    e.preventDefault();
    
    // Get the row identifier
    var slno = $(this).data('slno');

    // Get values from visible and hidden APEX items
    var batchQty   = $('#BATCH_QTY' + slno).val();
    var outputQty  = $('#OUTPUT_QTY' + slno).val();
    var lineId     = $('#LINE_ID' + slno).val();
    var poOrderId  = $('#PO_ORDER_ID' + slno).val();
    var jobNo      = $('#JOB_NO' + slno).val();
    var batchId    = $('#BATCH_ID' + slno).val();
    var processId  = $('#PROCESS_ID' + slno).val();

    // Call APEX server-side process via AJAX
    apex.server.process(
      "SET_VALUE_GET_URL",
      {
        x01: batchQty,
        x02: outputQty,
        x03: lineId,
        x04: poOrderId,
        x05: jobNo,
        x06: batchId,
        x07: processId
      },
      {
        success: function (data) {
          if (data.url) {
            window.location.href = data.url;
          } else if (data.error) {
            apex.message.showError([{
              type: "error",
              location: "page",
              message: "Server error: " + data.error
            }]);
          }
        },
        error: function (xhr, status, error) {
          apex.message.showError([{
            type: "error",
            location: "page",
            message: "AJAX error: " + error
          }]);
        }
      }
    );
  });
});


```

### Key Components:


- Configure the APEX_ITEM and assign an ID to each APEX_ITEM.
- In the Global Variable Declaration section, assign the APEX_ITEM IDs.
- Extract values from APEX items (x01, x02, x03).
- Construct a URL with encoded values for the target page items.
- Redirect to page 265 with the extracted values.

## Thank You
##Sanjay Sikder
