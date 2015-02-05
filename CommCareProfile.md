## CommCare Application Profile

This document outlines the structure of the global application configuration which will be used in the converged CommCare app.

### Overview
In addition to the modular suites which structure interactions in CommCare, individual applications will require a more global configuration in order to replicate the configuration of a fully customized application. 

Many aspects of configuration are not declarative for the application's long-term usage (default property values, for instance) so although the profile is used to configure and update an application's behavior, it cannot be considered a purely declarative description of how the app is set up at any given time.

### Specific Axes of Configuration

An application's profile is considered to consist of the following types of data (with examples)
 
* Properties
** Default Locale
** Purge Frequency
** Logging Enabled
** etc...
* User/Login Data
** Image to be used on Login Page
** User Decorator Options (possibly)
* Feature Activation
** Form Checkoff
** Authentication
** HQ Integration
* Package Details
** Link to where the most trustworthy Application Profile is
** Suites which should be included, and their locations
* Storage Connectors

### Usage

CommCare applications will store the details of their profile in a somewhat decentralized manner after parsing a file and retrieving the configuration details. Profiles cannot meaningfully be stacked, that is to say that multiple profile documents won't be considered in effect at the same time. 

An application's initial profile will generally be defined by the jad property

Profile: 

which will provide an OpenRosa URI link to an XML definition (Often made available as an application resource). 

### Operations

Profile documents (once parsed and read) can trigger the following actions:

* Set the value of a property
* Force the value of a property to change
* Trigger a suite update

### Structure

The XML definition of a profile document is as follows

```xml

<profile version="1" update="jr://resource/profile.xml" requiredMajor="1" requiredMinor="0">
    
    <property key="purge-freq" value="7" force="true"/>
    <property key="PostURL" value="http://data.commcarehq.org/receiver/submit/test" force="true"/>
    <property key="PostTestURL" value="http://staging.commcarehq.org/receiver/submit/test" force="true"/>
    <property key="ota-restore-url" value="http://data.commcarehq.org/ota_restore/"/>
    <property key="ota-restore-url-testing" value="http://staging.commcarehq.org/ota_restore/"/>
    <property key="cc-review-days" value="7"/>
        
    <property key="cur_locale" value="sw"/>
    <property key="logenabled" value="Enabled"/>
    <property key="log_prop_weekly" value="log_short"/>
    <property key="log_prop_daily" value="log_never"/>
    
    
    <features>
        <checkoff active="true"/>
        <package active="false"/>
        <users active="true">
            <registration>http://dev.commcarehq.org/Pathfinder/user_registration</registration>
        </users>
    </features>
    
    <suite><resource id="pathfinder_houshold" version="1">
        <location authority="local">jr://resource/pathfinder_household.xml</location>
    </resource></suite>
</profile>

```
