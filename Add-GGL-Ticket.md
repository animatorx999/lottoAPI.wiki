## Add GGL Ticket
Use this API to add guaguale ticket for user.

### 14.1 Add GGL Ticket

URL Path: 
Service Domain/GGLTicket

Staging URL sample:<br>
>http://api.lttechstaging.pw/GGLTicket

### 14.2 Parameters:
<table>
  <tr>
    <th>Names</th>
    <th>Variable Names</th>
    <th>Type/Length</th>
    <th>Optional</th>
    <th>Descriptions</th>
    <th>Example</th>
  </tr>
<tr>
    <td>sign key</td>
    <td>key</td>
    <td>varchar(32)</td>
    <td>NOT</td>
    <td>Sign key generated using KEY parameter</td>
    <td>2b78f080c4014c4533baf2e8071b38db</td>
  </tr>
<tr>
    <td>Service Code</td>
    <td>com</td>
    <td>varchar(12)</td>
    <td>NOT</td>
    <td>Service code provide by LOTTECH</td>
    <td>lt</td>
  </tr>
<tr>
    <td>User ID</td>
    <td>uid</td>
    <td>varchar(20)</td>
    <td>NOT</td>
    <td>Account code pass by service partner</td>
    <td>mem001</td>
  </tr>

<tr>
    <td>ticket numbers</td>
    <td>ticketNo</td>
    <td>int</td>
    <td>YES</td>
    <td>Number of guaguale ticket to assign</td>
    <td>1-1000</td>
  </tr>

<tr>
    <td>ticket type</td>
    <td>ticketType</td>
    <td>int</td>
    <td>YES</td>
    <td>Type of guaguale ticket to assign</td>
    <td>0=bronze, 1=silver, 2=gold</td>
  </tr>
</table>

### 14.3 System Reply Identical
<table>
  <tr>
    <th>Names</th>
    <th>Variable Names</th>
    <th>Descriptions</th>
    <th>Example</th>
  </tr>
<tr>
    <td>Status Of Calls</td>
    <td>status</td>
    <td>Status reply by our system</td>
    <td>0</td>
  </tr>
<tr>
    <td>Detail message</td>
    <td>msg</td>
    <td>Detail messages reply by our system</td>
    <td>SUCCESS</td>
  </tr>
</table>

### 14.4 Error code
<table>
  <tr>
    <th>Error code Identical</th>
    <th>Descriptions</th>
  </tr>
<tr>
    <td>4002</td>
    <td>GGL TICKET TYPE ERROR, ONLY ALLOW 0,1,2</td>
  </tr>
<tr>
<tr>
    <td>4003</td>
    <td>GGL TICKET TOTAL ERROR, TOTAL MUST >=1 AND <=1000</td>
  </tr>
<tr>
<tr>
    <td>9996</td>
    <td>Wrong service code</td>
  </tr>
<tr>
    <td>9997</td>
    <td>Necessary param not exist</td>
  </tr>
<tr>
    <td>9998</td>
    <td>Invalid action</td>
  </tr>
<tr>
    <td>9999</td>
    <td>Invalid sign key</td>
  </tr>
<tr>
    <td>8888</td>
    <td>Under Maintenance</td>
  </tr>
</table>