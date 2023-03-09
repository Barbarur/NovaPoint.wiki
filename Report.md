
### Optional Parameters for this Solution:
- Include Site Collection Admins
- Global or SharePotin Admin UPN *(Required if need to include the Site Collection Admins)*
- Remove Admin after finish solution
- Include OneDrive
- Include Site Collections
- Include only Ms365 Group connected Team Sites *(It cannot be combined if OneDrives are included)*

## Site Collection and Subsite

### All site collections in the tenant ##

public class SiteCollAllReportParameters
    {
        public bool IncludeAdmins { get; set; } = false;
        public string AdminUPN { get; set; } = "";
        public bool RemoveAdmin { get; set; } = false;
        public bool IncludePersonalSite { get; set; } = false;
        public bool IncludeShareSite { get; set; } = true;
        public bool GroupIdDefined { get; set; } = false;
    }
}

## Document Library / Item List

### all lists in a single site collections ###

internal string SiteUrl;
        public bool IncludeSystemLists { get; set; } = false;
        public bool IncludeResourceLists { get; set; } = false;


### all lists in all site collections ###

// Required parameters for the current report
        internal string SiteAdminUPN;
        // Optional parameters related to filter sites
        public bool RemoveAdmin { get; set; } = false;
        public bool IncludeShareSite { get; set; } = true;
        public bool IncludePersonalSite { get; set; } = false;
        public bool GroupIdDefined { get; set; } = false;
        // Optional parameters to filter lists
        public bool IncludeSystemLists { get; set; } = false;
        public bool IncludeResourceLists { get; set; } = false;


## File / Item ##

### Item for a single list in a site ###
// Required parameters for the current report
        internal string SiteUrl;
        internal string ListName;


### Item for all list in a site ###
// Required parameters for the current report
        internal string SiteUrl;
        public bool IncludeSystemLists { get; set; } = false;
        public bool IncludeResourceLists { get; set; } = false;



## User ##

### Set Admin for all Site Collections ###
internal string SiteUrl;