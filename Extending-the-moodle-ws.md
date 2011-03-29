# Extending the Ok Tech Moodle Web Service (the easy way) :


## 1. Add a function in class mdl_soapserver.class.php :
```php
    /**  rev 1.8.2
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
              return $this->send($this->to_soap_array(parent :: get_message_contacts ($client,$sesskey,$userid,$useridfield
            ), 'contacts', 'userRecord', get_string('nocontacts', 'local_wspp')));
    }
```

## 2. Create the parent function in script server.class.php :
```php
   /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
        // step 1 generate the return array and pass it acros filtering process
        $ret= array();
        return filter_users($client,$ret);
    }
```

## 3. Generate the new WSDL :

```diff
ppollet@prope:/var/www/moodle.195/wspp$ diff -U 3 moodlewsdl2.xml.sav moodlewsdl3.xml 
--- moodlewsdl2.xml.sav 2011-03-28 12:42:58.448628193 +0200                           
+++ moodlewsdl3.xml     2011-03-29 09:16:57.576841356 +0200                           
@@ -1914,6 +1914,15 @@                                                                
   <message name="get_last_changesResponse">                                          
     <part name="get_last_changesReturn" type="tns:changeRecordArray"/>               
   </message>                                                                         
+  <message name="get_message_contactsRequest">                                       
+    <part name="client" type="xsd:int"/>                                             
+    <part name="sesskey" type="xsd:string"/>
+    <part name="userid" type="xsd:string"/>
+    <part name="useridfield" type="xsd:string"/>
+  </message>
+  <message name="get_message_contactsResponse">
+    <part name="get_message_contactsReturn" type="tns:userRecordArray"/>
+  </message>
   <message name="get_messagesRequest">
     <part name="client" type="xsd:int"/>
     <part name="sesskey" type="xsd:string"/>
@@ -2708,6 +2717,10 @@
       <wsdl:input message="tns:get_last_changesRequest"/>
       <wsdl:output message="tns:get_last_changesResponse"/>
     </wsdl:operation>
+    <wsdl:operation name="get_message_contacts">
+      <wsdl:input message="tns:get_message_contactsRequest"/>
+      <wsdl:output message="tns:get_message_contactsResponse"/>
+    </wsdl:operation>
     <wsdl:operation name="get_messages">
       <wsdl:input message="tns:get_messagesRequest"/>
       <wsdl:output message="tns:get_messagesResponse"/>
@@ -3743,6 +3756,15 @@
         <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl2" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"/>
       </wsdl:output>
     </wsdl:operation>
+    <wsdl:operation name="get_message_contacts">
+      <soap:operation soapAction="CFGWWWROOT/wspp/service_pp2.php&amp;method=get_message_contacts" style="rpc"/>
+      <wsdl:input>
+        <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl2" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"/>
+      </wsdl:input>
+      <wsdl:output>
+        <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl2" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"/>
+      </wsdl:output>
+    </wsdl:operation>
     <wsdl:operation name="get_messages">
       <soap:operation soapAction="CFGWWWROOT/wspp/service_pp2.php&amp;method=get_messages" style="rpc"/>
       <wsdl:input>

```
## 4. Testing with SoapUi :

[[images/new_wsdl_project_dialog.png |frame |alt=new wsdl project under SoapUi]]

[[images/new_wsdl_project_tree.png |frame |alt=the wsdl project tree under SoapUi]]

## 5. First success : 

[[images/wsdl_login.png |frame |alt=login operation]]

[[images/get_message_contacts_no_user.png|frame |alt=login trial with no user specified]]

## 6. Add client validation and parameter checking in server.class.php :

```php
 /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
        global $CFG,$USER;
        if (empty($CFG->messaging))
            return $this->error(get_string('ws_messaingdisabled', 'local_wspp'));

        if (!$this->validate_client($client, $sesskey,__FUNCTION__)) {
            return $this->error(get_string('ws_invalidclient', 'local_wspp'));
        }
        if (empty($userid)) {  //it is me 
            $userid=$USER->id;
            $useridfield='id';
        }
        if (!$user = ws_get_record("user",$useridfield, $userid)) {
            return $this->error(get_string('ws_userunknown','local_wspp',$useridfield.'='.$userid));
        }

         // step 1 generate the return array and pass it acros filtering process
        $ret= array();
        return filter_users($client,$ret);
    }
```

[[images/get_message_contacts_first_trial_userid_not_empty.png |frame |alt=first trial empty answer]]

[[images/get_message_contacts_invalid_user.png|frame |alt= trial with invalid user]]

[[images/get_message_contacts_no_user.png|frame |alt=login trial with no user specified]]

## 6.bis Check for permissions

```php
     /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
        global $CFG,$USER;
        if (empty($CFG->messaging))
            return $this->error(get_string('ws_messaingdisabled', 'local_wspp'));

        if (!$this->validate_client($client, $sesskey,__FUNCTION__)) {
            return $this->error(get_string('ws_invalidclient', 'local_wspp'));
        }
        if (empty($userid)) {  //it is me that send it
            $userid=$USER->id;
            $useridfield='id';
        }

        if (!$user = ws_get_record("user",$useridfield, $userid)) {
            return $this->error(get_string('ws_userunknown','local_wspp',$useridfield.'='.$userid));
        }

        if ($user->id !=$USER->id && !$this->has_capability('moodle/site:readallmessages', CONTEXT_SYSTEM, 0)) {
                return $this->error(get_string('ws_operationnotallowed','local_wspp'));
        }
         // step 1 generate the return array and pass it acros filtering process
        //$ret= array();
        return filter_users($client,$ret);
    }

```

## 7. Fix the translation strings :

[[images/get_message_contacts_translation_ok.png|frame |alt=translation OK]]

## 8. The real job : retrieve contacts from Moodle database :

```php
     /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
        global $CFG,$USER;
        if (empty($CFG->messaging))
            return $this->error(get_string('ws_messaingdisabled', 'local_wspp'));

        if (!$this->validate_client($client, $sesskey,__FUNCTION__)) {
            return $this->error(get_string('ws_invalidclient', 'local_wspp'));
        }
        if (empty($userid)) {  //it is me that send it
            $userid=$USER->id;
            $useridfield='id';
        }

        if (!$user = ws_get_record("user",$useridfield, $userid)) {
            return $this->error(get_string('ws_userunknown','local_wspp',$useridfield.'='.$userid));
        }

        if ($user->id !=$USER->id && !$this->has_capability('moodle/site:readallmessages', CONTEXT_SYSTEM, 0)) {
                return $this->error(get_string('ws_operationnotallowed','local_wspp'));
        }


    // get all in our contactlist who are not blocked in our contact list
    // and count messages we have waiting from each of them
    $contactsql = "SELECT u.id, u.firstname, u.lastname, u.picture,
                          u.imagealt, u.lastaccess, count(m.id) as messagecount
                   FROM {$CFG->prefix}message_contacts mc
                   JOIN {$CFG->prefix}user u
                      ON u.id = mc.contactid
                   LEFT OUTER JOIN {$CFG->prefix}message m
                      ON m.useridfrom = mc.contactid
                      AND m.useridto = {$user->id}
                   WHERE mc.userid = {$user->id}
                         AND mc.blocked = 0
                   GROUP BY u.id, u.firstname, u.lastname, u.picture,
                            u.imagealt, u.lastaccess
                   ORDER BY u.firstname ASC";
        $ret=ws_get_records_sql($contactsql);
         // step 1 generate the return array and pass it acros filtering process
        //$ret= array();
        return filter_users($client,$ret);
    }
```

[[images/get_message_contacts_2_answers.png|frame |alt=trial with an user and two contacts]]

## 8.bis In case of trouble : add debugging info 

```php
     /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return userRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
        global $CFG,$USER;
        if (empty($CFG->messaging))
            return $this->error(get_string('ws_messaingdisabled', 'local_wspp'));

        if (!$this->validate_client($client, $sesskey,__FUNCTION__)) {
            return $this->error(get_string('ws_invalidclient', 'local_wspp'));
        }
        if (empty($userid)) {  //it is me that send it
            $userid=$USER->id;
            $useridfield='id';
        }

        if (!$user = ws_get_record("user",$useridfield, $userid)) {
            return $this->error(get_string('ws_userunknown','local_wspp',$useridfield.'='.$userid));
        }

        if ($user->id !=$USER->id && !$this->has_capability('moodle/site:readallmessages', CONTEXT_SYSTEM, 0)) {
                return $this->error(get_string('ws_operationnotallowed','local_wspp'));
        }


    // get all in our contactlist who are not blocked in our contact list
    // and count messages we have waiting from each of them
    $contactsql = "SELECT u.id, u.firstname, u.lastname, u.picture,
                          u.imagealt, u.lastaccess, count(m.id) as messagecount
                   FROM {$CFG->prefix}message_contacts mc
                   JOIN {$CFG->prefix}user u
                      ON u.id = mc.contactid
                   LEFT OUTER JOIN {$CFG->prefix}message m
                      ON m.useridfrom = mc.contactid
                      AND m.useridto = {$user->id}
                   WHERE mc.userid = {$user->id}
                         AND mc.blocked = 0
                   GROUP BY u.id, u.firstname, u.lastname, u.picture,
                            u.imagealt, u.lastaccess
                   ORDER BY u.firstname ASC";
         $this->debug_output($contactsql);
        $ret=ws_get_records_sql($contactsql);
        $this->debug_output(print_r($ret,true));
         // step 1 generate the return array and pass it acros filtering process
        //$ret= array();
        return filter_users($client,$ret);
    }
```

## 9. Customizing the returned data : create a class contactRecors 
```php
     /**  rev 1.8
     * retrieve all contacts of user identified by userid
     * @param int $client
     * @param string $sesskey
     * @param string $userid
     * @param string $useridfield
     * @return contactRecord[]
     */

    public function get_message_contacts ($client,$sesskey,$userid,$useridfield) {
              return $this->send($this->to_soap_array(parent :: get_message_contacts ($client,$sesskey,$userid,$useridfield
            ), 'contacts', 'contactRecord', get_string('nocontacts', 'local_wspp')));
    }
```

```php
<?php
/**
 *
 * @package	MoodleWS
 * @copyright	(c) P.Pollet 2007 under GPL
 */
class contactRecord {
	/**
	* @var string
	*/
	public $error;
	/**
	* @var integer
	*/
	public $id;
	/**
	* @var string
	*/
	public $auth;
	/**
	* @var integer
	*/
	public $confirmed;
	/**
	* @var integer
	*/
	public $policyagreed;
	/**
	* @var integer
	*/
	public $deleted;
	/**
	* @var string
	*/
	public $username;
	/**
	* @var string
	*/
	public $idnumber;
	/**
	* @var string
	*/
	public $firstname;
	/**
	* @var string
	*/
	public $lastname;
	/**
	* @var string
	*/
	public $email;
	/**
	* @var string
	*/
	public $icq;
	/**
	* @var integer
	*/
	public $emailstop;
	/**
	* @var string
	*/
	public $skype;
	/**
	* @var string
	*/
	public $yahoo;
	/**
	* @var string
	*/
	public $aim;
	/**
	* @var string
	*/
	public $msn;
	/**
	* @var string
	*/
	public $phone1;
	/**
	* @var string
	*/
	public $phone2;
	/**
	* @var string
	*/
	public $institution;
	/**
	* @var string
	*/
	public $department;
	/**
	* @var string
	*/
	public $address;
	/**
	* @var string
	*/
	public $city;
	/**
	* @var string
	*/
	public $country;
	/**
	* @var string
	*/
	public $lang;
	/**
	* @var integer
	*/
	public $timezone;
	/**
	* @var integer
	*/
	public $mnethostid;
	/**
	* @var string
	*/
	public $lastip;
	/**
	* @var string
	*/
	public $theme;
	/**
	* @var string
	*/
	public $description;
	/**
	* @var integer
	*/
	public $role;
	/**
	* @var profileitemRecord[]
	*/
	public $profile;
        /**
    * @var integer
    */
    public $messagecount;
        /**
    * @var integer
    */
    public $online;

	/**
	* default constructor for class userRecord
	* @return userRecord
	*/	 public function contactRecord() {
		 $this->error='';
		 $this->id=0;
		 $this->auth='';
		 $this->confirmed=0;
		 $this->policyagreed=0;
		 $this->deleted=0;
		 $this->username='';
		 $this->idnumber='';
		 $this->firstname='';
		 $this->lastname='';
		 $this->email='';
		 $this->icq='';
		 $this->emailstop=0;
		 $this->skype='';
		 $this->yahoo='';
		 $this->aim='';
		 $this->msn='';
		 $this->phone1='';
		 $this->phone2='';
		 $this->institution='';
		 $this->department='';
		 $this->address='';
		 $this->city='';
		 $this->country='';
		 $this->lang='';
		 $this->timezone=0;
		 $this->mnethostid=0;
		 $this->lastip='';
		 $this->theme='';
		 $this->description='';
		 $this->role=0;
		 $this->profile=array();
         $this->messagecount=0;
         $this->online=0;
	}
	/* get accessors */

	/**
	* @return string
	*/
	public function getError(){
		 return $this->error;
	}


	/**
	* @return integer
	*/
	public function getId(){
		 return $this->id;
	}


	/**
	* @return string
	*/
	public function getAuth(){
		 return $this->auth;
	}


	/**
	* @return integer
	*/
	public function getConfirmed(){
		 return $this->confirmed;
	}


	/**
	* @return integer
	*/
	public function getPolicyagreed(){
		 return $this->policyagreed;
	}


	/**
	* @return integer
	*/
	public function getDeleted(){
		 return $this->deleted;
	}


	/**
	* @return string
	*/
	public function getUsername(){
		 return $this->username;
	}


	/**
	* @return string
	*/
	public function getIdnumber(){
		 return $this->idnumber;
	}


	/**
	* @return string
	*/
	public function getFirstname(){
		 return $this->firstname;
	}


	/**
	* @return string
	*/
	public function getLastname(){
		 return $this->lastname;
	}


	/**
	* @return string
	*/
	public function getEmail(){
		 return $this->email;
	}


	/**
	* @return string
	*/
	public function getIcq(){
		 return $this->icq;
	}


	/**
	* @return integer
	*/
	public function getEmailstop(){
		 return $this->emailstop;
	}


	/**
	* @return string
	*/
	public function getSkype(){
		 return $this->skype;
	}


	/**
	* @return string
	*/
	public function getYahoo(){
		 return $this->yahoo;
	}


	/**
	* @return string
	*/
	public function getAim(){
		 return $this->aim;
	}


	/**
	* @return string
	*/
	public function getMsn(){
		 return $this->msn;
	}


	/**
	* @return string
	*/
	public function getPhone1(){
		 return $this->phone1;
	}


	/**
	* @return string
	*/
	public function getPhone2(){
		 return $this->phone2;
	}


	/**
	* @return string
	*/
	public function getInstitution(){
		 return $this->institution;
	}


	/**
	* @return string
	*/
	public function getDepartment(){
		 return $this->department;
	}


	/**
	* @return string
	*/
	public function getAddress(){
		 return $this->address;
	}


	/**
	* @return string
	*/
	public function getCity(){
		 return $this->city;
	}


	/**
	* @return string
	*/
	public function getCountry(){
		 return $this->country;
	}


	/**
	* @return string
	*/
	public function getLang(){
		 return $this->lang;
	}


	/**
	* @return integer
	*/
	public function getTimezone(){
		 return $this->timezone;
	}


	/**
	* @return integer
	*/
	public function getMnethostid(){
		 return $this->mnethostid;
	}


	/**
	* @return string
	*/
	public function getLastip(){
		 return $this->lastip;
	}


	/**
	* @return string
	*/
	public function getTheme(){
		 return $this->theme;
	}


	/**
	* @return string
	*/
	public function getDescription(){
		 return $this->description;
	}


	/**
	* @return integer
	*/
	public function getRole(){
		 return $this->role;
	}


	/**
	* @return profileitemRecord[]
	*/
	public function getProfile(){
		 return $this->profile;
	}

    /**
    * @return integer
    */
    public function getOnline(){
         return $this->online;
    }

       /**
    * @return integer
    */
    public function getMessagecount(){
         return $this->messagecount;
    }


	/*set accessors */

	/**
	* @param string $error
	* @return void
	*/
	public function setError($error){
		$this->error=$error;
	}


	/**
	* @param integer $id
	* @return void
	*/
	public function setId($id){
		$this->id=$id;
	}


	/**
	* @param string $auth
	* @return void
	*/
	public function setAuth($auth){
		$this->auth=$auth;
	}


	/**
	* @param integer $confirmed
	* @return void
	*/
	public function setConfirmed($confirmed){
		$this->confirmed=$confirmed;
	}


	/**
	* @param integer $policyagreed
	* @return void
	*/
	public function setPolicyagreed($policyagreed){
		$this->policyagreed=$policyagreed;
	}


	/**
	* @param integer $deleted
	* @return void
	*/
	public function setDeleted($deleted){
		$this->deleted=$deleted;
	}


	/**
	* @param string $username
	* @return void
	*/
	public function setUsername($username){
		$this->username=$username;
	}


	/**
	* @param string $idnumber
	* @return void
	*/
	public function setIdnumber($idnumber){
		$this->idnumber=$idnumber;
	}


	/**
	* @param string $firstname
	* @return void
	*/
	public function setFirstname($firstname){
		$this->firstname=$firstname;
	}


	/**
	* @param string $lastname
	* @return void
	*/
	public function setLastname($lastname){
		$this->lastname=$lastname;
	}


	/**
	* @param string $email
	* @return void
	*/
	public function setEmail($email){
		$this->email=$email;
	}


	/**
	* @param string $icq
	* @return void
	*/
	public function setIcq($icq){
		$this->icq=$icq;
	}


	/**
	* @param integer $emailstop
	* @return void
	*/
	public function setEmailstop($emailstop){
		$this->emailstop=$emailstop;
	}


	/**
	* @param string $skype
	* @return void
	*/
	public function setSkype($skype){
		$this->skype=$skype;
	}


	/**
	* @param string $yahoo
	* @return void
	*/
	public function setYahoo($yahoo){
		$this->yahoo=$yahoo;
	}


	/**
	* @param string $aim
	* @return void
	*/
	public function setAim($aim){
		$this->aim=$aim;
	}


	/**
	* @param string $msn
	* @return void
	*/
	public function setMsn($msn){
		$this->msn=$msn;
	}


	/**
	* @param string $phone1
	* @return void
	*/
	public function setPhone1($phone1){
		$this->phone1=$phone1;
	}


	/**
	* @param string $phone2
	* @return void
	*/
	public function setPhone2($phone2){
		$this->phone2=$phone2;
	}


	/**
	* @param string $institution
	* @return void
	*/
	public function setInstitution($institution){
		$this->institution=$institution;
	}


	/**
	* @param string $department
	* @return void
	*/
	public function setDepartment($department){
		$this->department=$department;
	}


	/**
	* @param string $address
	* @return void
	*/
	public function setAddress($address){
		$this->address=$address;
	}


	/**
	* @param string $city
	* @return void
	*/
	public function setCity($city){
		$this->city=$city;
	}


	/**
	* @param string $country
	* @return void
	*/
	public function setCountry($country){
		$this->country=$country;
	}


	/**
	* @param string $lang
	* @return void
	*/
	public function setLang($lang){
		$this->lang=$lang;
	}


	/**
	* @param integer $timezone
	* @return void
	*/
	public function setTimezone($timezone){
		$this->timezone=$timezone;
	}


	/**
	* @param integer $mnethostid
	* @return void
	*/
	public function setMnethostid($mnethostid){
		$this->mnethostid=$mnethostid;
	}


	/**
	* @param string $lastip
	* @return void
	*/
	public function setLastip($lastip){
		$this->lastip=$lastip;
	}


	/**
	* @param string $theme
	* @return void
	*/
	public function setTheme($theme){
		$this->theme=$theme;
	}


	/**
	* @param string $description
	* @return void
	*/
	public function setDescription($description){
		$this->description=$description;
	}


	/**
	* @param integer $role
	* @return void
	*/
	public function setRole($role){
		$this->role=$role;
	}


	/**
	* @param profileitemRecord[] $profile
	* @return void
	*/
	public function setProfile($profile){
		$this->profile=$profile;
	}

    /**
    * @param integer $messagecount
    * @return void
    */
    public function setMessageCount($messagecount){
        $this->timezone=$messageCount;
    }

       /**
    * @param integer $messagecount
    * @return void
    */
    public function setOnline($online){
        $this->online=$online;
    }

}

?>

```
## 10. Don't forget to update the WSDL ! 
```diff
ppollet@prope:/var/www/moodle.195/wspp$ diff moodlewsdl2.xml moodlewsdl3.xml                                                                                   
1020,1064d1019                                                                                                                                                 
<       <xsd:complexType name="contactRecordArray">                                                                                                            
<         <xsd:complexContent>                                                                                                                                 
<           <xsd:restriction base="SOAP-ENC:Array">                                                                                                            
<             <xsd:attribute ref="SOAP-ENC:arrayType" wsdl:arrayType="tns:contactRecord[]"/>                                                                   
<           </xsd:restriction>                                                                                                                                 
<         </xsd:complexContent>                                                                                                                                
<       </xsd:complexType>                                                                                                                                     
<       <xsd:complexType name="contactRecord">                                                                                                                 
<         <xsd:all>                                                                                                                                            
<           <xsd:element name="address" type="xsd:string"/>                                                                                                    
<           <xsd:element name="aim" type="xsd:string"/>                                                                                                        
<           <xsd:element name="auth" type="xsd:string"/>                                                                                                       
<           <xsd:element name="city" type="xsd:string"/>
<           <xsd:element name="confirmed" type="xsd:int"/>
<           <xsd:element name="country" type="xsd:string"/>
<           <xsd:element name="deleted" type="xsd:int"/>
<           <xsd:element name="department" type="xsd:string"/>
<           <xsd:element name="description" type="xsd:string"/>
<           <xsd:element name="email" type="xsd:string"/>
<           <xsd:element name="emailstop" type="xsd:int"/>
<           <xsd:element name="error" type="xsd:string"/>
<           <xsd:element name="firstname" type="xsd:string"/>
<           <xsd:element name="icq" type="xsd:string"/>
<           <xsd:element name="id" type="xsd:int"/>
<           <xsd:element name="idnumber" type="xsd:string"/>
<           <xsd:element name="institution" type="xsd:string"/>
<           <xsd:element name="lang" type="xsd:string"/>
<           <xsd:element name="lastip" type="xsd:string"/>
<           <xsd:element name="lastname" type="xsd:string"/>
<           <xsd:element name="messagecount" type="xsd:int"/>
<           <xsd:element name="mnethostid" type="xsd:int"/>
<           <xsd:element name="msn" type="xsd:string"/>
<           <xsd:element name="online" type="xsd:int"/>
<           <xsd:element name="phone1" type="xsd:string"/>
<           <xsd:element name="phone2" type="xsd:string"/>
<           <xsd:element name="policyagreed" type="xsd:int"/>
<           <xsd:element name="profile" type="tns:profileitemRecordArray"/>
<           <xsd:element name="role" type="xsd:int"/>
<           <xsd:element name="skype" type="xsd:string"/>
<           <xsd:element name="theme" type="xsd:string"/>
<           <xsd:element name="timezone" type="xsd:int"/>
<           <xsd:element name="username" type="xsd:string"/>
<           <xsd:element name="yahoo" type="xsd:string"/>
<         </xsd:all>
<       </xsd:complexType>
1969c1924
<     <part name="get_message_contactsReturn" type="tns:contactRecordArray"/>
---
>     <part name="get_message_contactsReturn" type="tns:userRecordArray"/>

```

[[images/get_message_contacts_with_contactRecord.png|frame |alt=answer with return type contactRecord]]


## 11. Adding missing information to the returned record (filtering)

```php
  return filter_contacts($client,$ret);
```

```php

function filter_contacts($client, $msgs) {
    $res = array ();
    foreach ($msgs as $msg) {
        $msg = filter_contact($client, $msg);
        if ($msg)
            $res[] = $msg;
    }
    return $res;

}
```

```php
/**
 * rev 1.8.3 a contact is a regular Moodle user plus tow informations
 * about online status and messages count (see record classes/contactRecord)
 * messagecount has been retrieved in the SQL
 * online is computed here
 */
function filter_contact ($client, $user) {
    global $CFG;
   if (!empty ($user->error))
        return $user;
   // add whatever is needed for regular user
   if (!$user=filter_user($client,$user))
    return false;
    // check status
    $timetoshowusers = 300; //Seconds default
    if (isset($CFG->block_online_users_timetosee)) {
        $timetoshowusers = $CFG->block_online_users_timetosee * 60;
    }
    // time which a user is counting as being active since
    $timefrom = time()-$timetoshowusers;
    $user->online=$user->lastaccess >= $timefrom;
    return $user;

}


```
[[images/get_message_contacts_final.png|frame |alt=final testing (online and message count)]]


## 12. Fixing the WSDL for 'old clients' :

```diff
Index: moodlewsdl.xml
===================================================================
--- moodlewsdl.xml	(revision 492)
+++ moodlewsdl.xml	(working copy)

@@ -71,7 +70,56 @@
 					</xsd:restriction>
 				</xsd:complexContent>
 			</xsd:complexType>
+			
+			    <xsd:complexType name="contactRecord">
+        <xsd:all>
+          <xsd:element name="address" type="xsd:string"/>
+          <xsd:element name="aim" type="xsd:string"/>
+          <xsd:element name="auth" type="xsd:string"/>
+          <xsd:element name="city" type="xsd:string"/>
+          <xsd:element name="confirmed" type="xsd:int"/>
+          <xsd:element name="country" type="xsd:string"/>
+          <xsd:element name="deleted" type="xsd:int"/>
+          <xsd:element name="department" type="xsd:string"/>
+          <xsd:element name="description" type="xsd:string"/>
+          <xsd:element name="email" type="xsd:string"/>
+          <xsd:element name="emailstop" type="xsd:int"/>
+          <xsd:element name="error" type="xsd:string"/>
+          <xsd:element name="firstname" type="xsd:string"/>
+          <xsd:element name="icq" type="xsd:string"/>
+          <xsd:element name="id" type="xsd:int"/>
+          <xsd:element name="idnumber" type="xsd:string"/>
+          <xsd:element name="institution" type="xsd:string"/>
+          <xsd:element name="lang" type="xsd:string"/>
+          <xsd:element name="lastip" type="xsd:string"/>
+          <xsd:element name="lastname" type="xsd:string"/>
+          <xsd:element name="messagecount" type="xsd:int"/>
+          <xsd:element name="mnethostid" type="xsd:int"/>
+          <xsd:element name="msn" type="xsd:string"/>
+          <xsd:element name="online" type="xsd:int"/>
+          <xsd:element name="phone1" type="xsd:string"/>
+          <xsd:element name="phone2" type="xsd:string"/>
+          <xsd:element name="policyagreed" type="xsd:int"/>
+          <xsd:element name="profile" type="tns:profileitemRecords"/>
+          <xsd:element name="role" type="xsd:int"/>
+          <xsd:element name="skype" type="xsd:string"/>
+          <xsd:element name="theme" type="xsd:string"/>
+          <xsd:element name="timezone" type="xsd:int"/>
+          <xsd:element name="username" type="xsd:string"/>
+          <xsd:element name="yahoo" type="xsd:string"/>
+        </xsd:all>
+      </xsd:complexType>
+			
 
+			<xsd:complexType name="contactRecords">
+				<xsd:complexContent>
+					<xsd:restriction base="SOAP-ENC:Array">
+						<xsd:attribute ref="SOAP-ENC:arrayType"
+							wsdl:arrayType="tns:contactRecord[]" />
+					</xsd:restriction>
+				</xsd:complexContent>
+			</xsd:complexType>
+
 			<xsd:complexType name="groupRecord">
 				<xsd:all>
 					<xsd:element name="error" type="xsd:string" />
@@ -1689,8 +1737,12 @@
                 </xsd:all>
         </xsd:complexType>
 	
+         <xsd:complexType name="getMessageContactsReturn">
+                <xsd:all>
+                        <xsd:element name="contacts" type="tns:contactRecords" />
+                </xsd:all>
+        </xsd:complexType>
 
-
 		</xsd:schema>
 	</types>
 

@@ -2637,8 +2690,21 @@
         <part name="message" type="xsd:string" />
 	</message>
 	
+	
+	<message name="get_message_contactsRequest">
+		<part name="client" type="xsd:int" />
+		<part name="sesskey" type="xsd:string" />
+        <part name="userid" type="xsd:string" />
+        <part name="useridfield" type="xsd:string" />
 
+	</message>
 
+	<message name="get_message_contactsResponse">
+		<part name="return" type="tns:getMessageContactsReturn" />
+	</message>
+	
+
+
 	<portType name="MoodleWSPortType">
 		<operation name="login">
 			<documentation>MoodleWS Client Login</documentation>
@@ -3618,6 +3684,12 @@
                 <input message="tns:message_sendRequest" />
                 <output message="tns:affectResponse" />
         </operation>
+        
+        <operation name="get_message_contacts">
+                <documentation>MoodleWS: Get user's contacts in Moodle messaging </documentation>
+                <input message="tns:get_message_contactsRequest" />
+                <output message="tns:get_message_contactsResponse" />
+        </operation>
 	
 	
 	</portType>
@@ -5445,6 +5517,16 @@
                 <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" />
                 </output>
         </operation>
+        
+         <operation name="get_message_contacts">
+                <soap:operation soapAction="CFGWWWROOT/wspp/wsdl#get_message_contacts" style="rpc" />
+                <input>
+                <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" />
+                </input>
+                <output>
+                <soap:body use="encoded" namespace="CFGWWWROOT/wspp/wsdl" encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" />
+                </output>
+        </operation>
 
 	</binding>
 	<service name="MoodleWS">

```


