## Remove a user from all Site Collections ##

// Required parameters for the current report
        internal string AdminUPN;
        internal string DeleteUserUPN;
        // Optional parameters for the current report related to Sites
        public bool RemoveAdmin { get; set; } = false;
        public bool IncludeShareSite { get; set; } = true;
        public bool IncludePersonalSite { get; set; } = false;
        public bool GroupIdDefined { get; set; } = false;

&nbsp;

## Remove versions for all Files / Items in a Site ##

// Required parameters for the current report
        internal string SiteUrl;
        internal string ListName;
        // Optional parameters related to filter sites
        public bool DeleteAll { get; set; } = false;
        public int VersionsToKeep { get; set; } = 100;
        public bool Recycle { get; set; } = false;

&nbsp;


## Remove a user from all Site Collections ##

internal readonly string TargetUserUPN;
        internal readonly bool IsSiteAdmin;
        public bool IncludeShareSite { get; set; } = true;
        public bool IncludePersonalSite { get; set; } = false;
        public bool GroupIdDefined { get; set; } = false;

&nbsp;
