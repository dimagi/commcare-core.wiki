# CommCare 2.0 Suite Definition

This document outlines the structure for CommCare 2.0 suite files, which define the core structure of a CommCare application. Suites are responsible for providing the details about what external files (xforms, locale, etc) are included in an application, as well as the structure of an application's menus, what data needs to be chosen before a form is entered, and how to select it.

### Abstract Data Type Definitions

#### Resources

XForms, Locale Files, and the Suite Registration files that are used for externalization all share common traits.

* External Definition (controlled by suite writers)
* Need for versioning
* Are parsed once retrieved, and then stored locally in a quick to use format
* May rely on other resources

These files will be considered resources in the external framework. Resources are files which are made available in suites, and are retrieved, processed, and persisted in a processed form. 

Resource file definitions are contained inside of suites, providing a unique resource identifier along with a set of possible locations for the file in increasing levels of locality (cache, local, remote).

#### Suites

A suite defines a set of resources and application behavior which is dependent on those resources. At a high level a suite generally resembles something akin to "BRAC Household Visit", containing the XForms for manipulating a household visit case, the menu options availabe in the suite menu 

Suites (being resources) are parsed and persisted in a processed form on a device, a uniquely identified suite absolutely defines an abstract datatype rather than a particular file, although a suite should generally be uniquely and fully described by an XML definition. 

Suites contain definitions for the following high level data types:
* Resources 
* Entries
* Views
* Details
* Menus
* Fixtures


#### The Session

The basic workflow through a CommCare application is that a user navigates through <menus> to an <entry> or <view> action which launches an XForm (loaded from a <resource>). <entry>'s and <view>'s can specify that certain data is needed before the form can be launched (the ID of Pregnant Mother's case, for instance), and specify what <detail> definitions should be used to view that data. The XForm to be entered, along with the data requested comprises a CommCare Session.

CommCare prioritizes the most relevant piece of information to be determined by the user at any given time. For example: If a user selects that they want to enter a menu which contains three entry events which all require a pregnant mother's ID, CommCare will have the user select the pregnant mother and place that information into the Session before requesting that the user select a form.

### Implementation Details

All of the datatypes described here will have a couple of concrete implementations. The most concrete implementation consists of the XML definition files which describe a suite. In addition to this implementation, there will be an internal definition for each datatype on the phone's RMS, along with the representation of the various resources (Locale files, etc). Maintaining an atomic definition for a module is one of the primary concerns of the system.

#### XPath, Instances, and Data Declarations

Many definitions inside of a suite call for the use of XPath to access data. Since there is no "main" instance, in the context of an CommCare application as there would be in an XForm, these XPath expressions are almost always evaluated against the abstract instances listed in [[the CommCare 2.0 spec|CommCare20Specs]], or a relative context defined elsewhere.


#### XML Definitions

The general definition of the datatypes in XML are as follows:

#### Text

Text nodes are used in multiple definitions to label text for an element. This is a surprisingly difficult operation, since the following are all use cases that need to be covered 

* Localized Strings
* Strings pulled from xml data instances
* Raw Strings

Since all of these elements need to be supported, there is a fairly rich text definition capability which utilizes the XPath query language. The essential definition follows this format

```xml

<suite version="1">

    <!-- Parse and cache the XForm -->
    <xform>
        <resource id="demo_pregnancy_registration" version="1">
           <location authority="local">./safe_mothers_registration.xml</location>
        </resource>
    </xform>

    <!-- Parse and cache the XForm -->
    <xform>
        <resource id="demo_pregnancy_followup" version="1">
           <location authority="local">./safe_mothers_followup.xml</location>
        </resource>
    </xform>

    <!-- Parse and cache the XForm -->
    <xform>
        <resource id="demo_pregnancy_referral" version="1">
     	   <location authority="local">./safe_mothers_referral.xml</location>
        </resource>
    </xform>
    
     <!-- Parse and cache the XForm -->
    <xform>
        <resource id="demo_pregnancy_close" version="1">
     	   <location authority="local">./safe_mothers_close.xml</location>
        </resource>
    </xform>
    
    <!-- Read and locally store the translation strings-->
    <locale language="default">
        <resource id="demo_cc_strings_default" version="1">
           <location authority="local">./demo_cc_en.txt</location>
           <location authority="remote">./demo_cc_en.txt</location>
        </resource>
    </locale>
    
    <!-- Read and locally store the translation strings-->
    <locale language="es">
        <resource id="demo_es_cc1" version="1">
           <location authority="local">./demo_cc_es.txt</location>
           <location authority="remote">./demo_cc_es.txt</location>
        </resource>
    </locale>
    
    <!-- Read and locally store the translation strings-->
    <locale language="es">
        <resource id="demo_strings_cc" version="1">
           <location authority="local">./messages_cc_default_es.txt</location>
           <location authority="remote">./messages_cc_default_es.txt</location>
        </resource>
    </locale>
    
    <!-- Define the short detail model for household cases -->
    <detail id="pregnancy_short">
        <title><text><locale id="entity.pregnancy"/></text></title>
        <field>
            <header width="60"><text><locale id="header.name"/></text></header>
            <template width="60"><text><xpath function="name"/></text></template>
        </field>
        <field>
            <header><text><locale id="header.id"/></text></header>
            <template><text><xpath function="@external-id"/></text></template>
        </field>
        <field>
            <header><text><locale id="header.age"/></text></header>
            <template><text><xpath function="age"/></text></template>
        </field>
    </detail>

    <!-- Define the long detail model for household cases -->
    <detail id="pregnancy_long">
        <title><text><locale id="entity.pregnancy"/></text></title>            
        <variables>
                <!---- Store the ID in a variable since we need to reference a separate case based on it -->
        	<caseid function="@case_id"/>
        </variables>
        <field>
            <header><text><locale id="header.name"/></text></header>
            <template><text><xpath function="name"/></text></template>
        </field>
        <field>
            <header><text><locale id="header.id"/></text></header>
            <template><text><xpath function="@external-id"/></text></template>
        </field>
        <field>
            <header><text><locale id="header.age"/></text></header>
            <template><text><xpath function="age"/></text></template>
        </field>
        <field>
            <header><text><locale id="header.opened"/></text></header>
            <template><text><xpath function="format_date(date(date-opened),'short')"/></text></template>
        </field>
        <field>
            <header><text><locale id="pregnancy.hirisk"/></text></header>
            <template><text><xpath function="if(prp_hrk=1,'Yes','No')"/></text></template>
        </field>
        <field>
            <header><text><locale id="pregnancy.openrefs"/></text></header>
            <!---- Count how many open referral cases there are which are associated with this case ---->
            <template><text><xpath function="count(instance('casedb')/casedb/case[@case_type='cc_demo_pregnancy_referral'][pregnancy_id=$caseid][@status='open'])"/></text></template>
        </field>
    </detail>
    
    <!-- Define the short detail model for household referrals -->
    <detail id="preg_ref_short">
        <title><text><locale id="referral"/></text></title>
        <variables>
                <!---- Store the ID in a variable since we need to reference a separate case based on it -->
        	<pregnancyid function="pregnancy_id"/>
        </variables>
        <field>
            <header width="60"><text><locale id="referral.header.name"/></text></header>
            <!---- Load the name of the pregnancy associated with this case ---->
            <template width="60"><text><xpath function="instance('casedb')/casedb/case[@case_id=$pregnancyid]/name"/></text></template>
        </field>
        <field>
            <header width="40"><text><locale id="header.dd"/></text></header>
            <template width="40"><text><xpath function="if(date(followup_date) - today() &lt;= 0,$today,
                                             if(date(followup_date) - today() &lt;= 1,$yesterday,
                                             format_date(date(followup_date),'short')))">
                                 <variable name="today">
	                             <locale id="pregnancy.suite.select.today"/>
	            	         </variable>
                                 <variable name="yesterday">
	                             <locale id="pregnancy.suite.select.yesterday"/>
	            	         </variable>
</xpath>
                                             </text></template>
        </field>
    </detail>

    <!-- Define the long detail model for household cases -->
    <detail id="preg_ref_long">    
    	<title><text><locale id="referral"/></text></title>
    	<variables>
                <!---- Store the ID in a variable since we need to reference a separate case based on it -->
        	<pregnancyid function="pregnancy_id"/>
        </variables>        
        <field>
            <header><text><locale id="header.name"/></text></header>
            <!---- Load the name of the pregnancy associated with this case ---->
            <template><text><xpath function="instance('casedb')/casedb/case[@case_id=$pregnancyid]/case_name"/></text></template>
        </field>
        <field>
            <header><text><locale id="referral.header.date_created"/></text></header>
            <template><text><xpath function="if(date(date-opened) - today() &lt;= 0,$today,
                                             if(date(date-opened) - today() &lt;= 1,$yesterday,
                                             format_date(date(date-opened),'short')))">
                                 <variable name="today">
	                             <locale id="pregnancy.suite.select.today"/>
	            	         </variable>
                                 <variable name="yesterday">
	                             <locale id="pregnancy.suite.select.yesterday"/>
	            	         </variable>
            </xpath></text></template>
        </field>
        <field>
            <header><text><locale id="header.dd"/></text></header>
            <template><text><xpath function="if(date(followup_date) - today() &lt;= 0,$today,
                                             if(date(followup_date) - today() &lt;= 1,$yesterday,
                                             format_date(date(followup_date),'short')))">
                                 <variable name="today">
	                             <locale id="pregnancy.suite.select.today"/>
	            	         </variable>
                                 <variable name="yesterday">
	                             <locale id="pregnancy.suite.select.yesterday"/>
	            	         </variable>
            </xpath></text></template>
        </field>
    </detail>

    <!-- Define entry actions for Household Visit Cases -->
    <entry>                   
        <form>http://dev.commcarehq.org/pregnancy-demo/registration</form>
        <command id="client-reg">
            <text><locale id="pregnancy.reg_new"/></text>
        </command>
    </entry>

    <entry>                   
        <form>http://dev.commcarehq.org/pregnancy-demo/followup</form>
        <command id="client-followup">
            <text><locale id="pregnancy.followup"/></text>
        </command>
         <session>
                <!---- Get the Case ID of a pregnancy case -->
        	<datum id="case_id" nodeset="instance('casedb')/casedb/case[@case_type='cc_demo_pregnancy']" value="./@case_id" detail-select="pregnancy_short" detail-confirm="pregnancy_long"/>
        </session>
    </entry>

    <entry>                   
        <form>http://dev.commcarehq.org/pregnancy-demo/referral</form>
        <command id="client-referral">
            <text><locale id="pregnancy.referral"/></text>
        </command>
        <session>
            <!---- First, list and select a pregnancy -->
            <datum id="pregnancy-case" nodeset="instance('casedb')/casedb/case[@case_type='cc_demo_pregnancy']" value="./@case_id" detail-select="pregnancy_short"/>
            <!---- Now, list all referrals which are bound to this pregnancy -->
            <datum id="case_id" nodeset="instance('casedb')/casedb/case[@case_type='cc_demo_pregnancy_referral'][pregnancy_id=instance('session')/session/data/pregnancy-case]" value="./@case_id" detail-select="preg_ref_short" detail-confirm="preg_ref_long"/>
        </session>
    </entry>
    
    <entry>
    	<form>http://dev.commcarehq.org/pregnancy-demo/close</form>
    	<command id="client-close">
            <text><locale id="pregnancy.close"/></text>
        </command>
        <session>
                <!---- Get the Case ID of a pregnancy case -->
        	<datum id="case_id" nodeset="instance('casedb')/casedb/case[@case_type='cc_demo_pregnancy']" value="./@case_id" detail-select="pregnancy_short" detail-confirm="pregnancy_long"/>                            
        </session>
    </entry>
    
    <menu id="client-visit">
    	<text><locale id="preg.menu"/></text>
    	<command id="client-reg"/>
    	<command id="client-followup"/>
    	<command id="client-referral"/>
    	<command id="client-close"/>
    </menu>
</suite>

```
