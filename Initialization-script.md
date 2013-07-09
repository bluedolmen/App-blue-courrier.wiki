# Introduction

These scripts completely initialize your Blue Courrier application by following this procedure:
* initOrganization(sitesOrg);
* initTrays(sites);
* initGroups(sites);
* deleteGroups(sites);
* initSecurityPolicy(securityPolicy);

Where sitesOrg, sites and securityPolicy describe the sites and the relationships beetween them.

# Organization building script

```
/*
   * Describes organization services
   */
  var sites = [
    "org-cabinet",
    "org-dg",
    "org-dga-moyens-generaux",
    "org-direction-informatique",
    "org-direction-informatique-service-projet",
    "org-direction-informatique-service-ressource",
    "org-direction-logistique",
    "org-direction-logistique-cellule-courrier",
    "org-dga-solidarites",
    "org-direction-enfance",
    "org-direction-enfance-service-famille",
    "org-direction-enfance-service-pmi",
    "org-direction-sociale",
    "org-direction-sociale-service-logement",
    "org-direction-sociale-service-social"
  ];
  
  /*
   * Describes parents' relationships
   *   child: parent
   */
  var sitesOrg = {
  "org-cabinet": {
      "parent": "",
      "canSign": true
    },
    "org-dg": {
      "parent": "",
      "canSign": true
    },
    "org-dga-moyens-generaux": {
      "parent": "org-dg",
      "canSign": true
    },
    "org-direction-informatique": {
      "parent": "org-dga-moyens-generaux",
      "canSign": true
    },
    "org-direction-informatique-service-projet": {
      "parent": "org-direction-informatique",
      "canSign": true
    },
    "org-direction-informatique-service-ressource": {
      "parent": "org-direction-informatique",
      "canSign": true
    },
    "org-direction-logistique": {
      "parent": "org-dga-moyens-generaux",
      "canSign": true
    },
    "org-direction-logistique-cellule-courrier": {
      "parent": "org-direction-logistique",
      "canSign": true
    },
    "org-dga-solidarites": {
      "parent": "org-dg",
      "canSign": true
    },
    "org-direction-enfance": {
      "parent": "org-dga-solidarites",
      "canSign": true
    },
    "org-direction-enfance-service-famille": {
      "parent": "org-direction-enfance",
      "canSign": true
    },
    "org-direction-enfance-service-pmi": {
      "parent": "org-direction-enfance",
      "canSign": true
    },
    "org-direction-sociale": {
      "parent": "org-dga-solidarites",
      "canSign": true
    },
    "org-direction-sociale-service-logement": {
      "parent": "org-direction-sociale",
      "canSign": true
    },
    "org-direction-sociale-service-social": {
      "parent": "org-direction-sociale",
      "canSign": true
    }
  }
  
  /*
   * Describes security policy
   */
  // Just do the same thing for other sites
  var securityPolicy = {
    "org-direction-sociale": {
      "SiteManager": ["user"],
      "SiteCollaborator": ["user1", "user2"],
      "ServiceManager": ["user3"],
      "ServiceAssistant": ["user4", "user5"],
      "ServiceInstructor": ["user6"]
    }
  };
```

# Application initialization

```
<import resource="classpath:/alfresco/extension/com/bluexml/alfresco/yamma/common/yamma-env.js">
  <import resource="/Company Home/Data Dictionary/Scripts/BlueDolmen-organization.js">
  
  var Console = {
    log: function(msg) {
      print(msg);
    }
  }
      
  /*
   * Initialiazes trays
   */
  function initTrays(sites) {
    Utils.forEach(sites, function(site) {
  
      var siteNode = siteService.getSite(site);;
      if (YammaUtils.isConfigSite(siteNode)) {
        return;
      } else {
        TraysUtils.createSiteTrays(siteNode);
      }
    });
  }
  
  /*
   * Initializes required groups based on sites
   */
  function initGroups(sites) {
    var g = groups.createRootGroup("BlueCourrier", "Blue Courrier groups");
    for (i in sites) {
      var s = sites[i];
      Console.log("# " + s);
      Console.log(g.createGroup("site_" + s + "_ServiceManager", s + " / Blue Courrier Manager"));
      Console.log(g.createGroup("site_" + s + "_ServiceAssistant", s + " / Blue Courrier Assistant"));
      Console.log(g.createGroup("site_" + s + "_ServiceInstructor", s + " / Blue Courrier Instructor"));
    }
  }
  
  function deleteGroups(sites) {
    var g = groups.getGroup("BlueCourrier");
    Console.log(g.deleteGroup());
  //  Console.log(people.deleteGroup("BlueCourrier));
    for (i in sites) {
      var s = sites[i];
      Console.log("# " + s);
      g = groups.getGroup("site_" + s + "_ServiceManager");
      Console.log(g.deleteGroup());
      g = groups.getGroup("site_" + s + "_ServiceAssistant");
      Console.log(g.deleteGroup());
      g = groups.getGroup("site_" + s + "_ServiceInstructor");
      Console.log(g.deleteGroup());
    }
  
  }
  
  /*
   * Initializes ACL based on securityPolicy
   */
  function initSecurityPolicy(securityPolicy) {
    for (service in securityPolicy) {
      Console.log("# Service " + service);
      
      var siteSecurityGroups = securityPolicy[service];
      for (siteSecurityGroup in siteSecurityGroups) {
        // j = ServiceManager...
        Console.log("## Site Security Group: " + siteSecurityGroup);
  //      var siteSecurityGroup = siteSecurityGroups[j];
  //      Console.log(siteSecurityGroupe);
        
        var target = "site_" + service + "_" + siteSecurityGroup;
        Console.log("Target = " + target);
        
        var gTarget = "GROUP_" + target;
        var g = people.getGroup(gTarget);
        Console.log(g);
        if (g) {
          var users = siteSecurityGroups[siteSecurityGroup];
          for (k in users) {
            var u = users[k];
            Console.log("Adding " + u + " to " + gTarget);
            try {
              //people.addAuthority(g, people.getPerson(u));
            } catch (e) {
              Console.log("Can't add authority " + u + " to " + target + " group. Maybe it already exists?");
            }
          }
        }
      }
    }
  }
    
  /*
   * Initializes sites signatures and relationships based on sitesOrg
   */
  function initOrganization(sitesOrg) {
    for (s in sitesOrg) {
      var config = sitesOrg[s];
      var r = "Site " + s + " set as a service";
      if (config.canSign || config.parent) {
        r += " with ";
        if (config.canSign) {
          r += "signature = " + config.canSign;
        }
        if (config.parent) {
          if (config.canSign) {
            r += " and";
          }
          r += " parent = " + config.parent;
        }
      }
      r += ".";
      Console.log(r);
      if (config.parent == "") {
        ServicesUtils.setAsService(s, {
          canSign: config.canSign
        });
      } else {
        ServicesUtils.setAsService(s, config);
      }
    }
  }
  
  initOrganization(sitesOrg);
  initTrays(sites);
  initGroups(sites);
  deleteGroups(sites);
  initSecurityPolicy(securityPolicy);
```
