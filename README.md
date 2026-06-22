# BDC-
New Client Acquisition 
-- =====================================================================
-- Automotive Sales Lead Tracking Database
-- Target: PostgreSQL (works with minor tweaks in MySQL/SQL Server too)
-- =====================================================================

CREATE TABLE sales_associates (
    associate_id    SERIAL PRIMARY KEY,
    first_name      VARCHAR(50)  NOT NULL,
    last_name       VARCHAR(50)  NOT NULL,
    email           VARCHAR(100) UNIQUE NOT NULL,
    phone           VARCHAR(20),
    hire_date       DATE,
    is_active       BOOLEAN      DEFAULT TRUE
);

CREATE TABLE leads (
    lead_id             SERIAL PRIMARY KEY,
    first_name          VARCHAR(50)  NOT NULL,
    last_name           VARCHAR(50)  NOT NULL,
    email               VARCHAR(100),
    phone               VARCHAR(20),
    lead_source         VARCHAR(50)  CHECK (lead_source IN
                            ('Walk-In','Website','Phone','Referral',
                             'Social Media','Third-Party Site','Event','Other')),
    status              VARCHAR(30)  NOT NULL DEFAULT 'New' CHECK (status IN
                            ('New','Contacted','Qualified','Test Drive Scheduled',
                             'Negotiating','Won','Lost','Inactive')),
    assigned_associate_id INT REFERENCES sales_associates(associate_id),
    created_at          TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE vehicle_interests (
    interest_id     SERIAL PRIMARY KEY,
    lead_id         INT REFERENCES leads(lead_id) ON DELETE CASCADE,
    make            VARCHAR(50),
    model           VARCHAR(50),
    model_year      INT,
    trim            VARCHAR(50),
    condition       VARCHAR(10) CHECK (condition IN ('New','Used','Certified')),
    budget_min      NUMERIC(10,2),
    budget_max      NUMERIC(10,2),
    trade_in        BOOLEAN DEFAULT FALSE
);

CREATE TABLE follow_ups (
    follow_up_id      SERIAL PRIMARY KEY,
    lead_id           INT REFERENCES leads(lead_id) ON DELETE CASCADE,
    associate_id      INT REFERENCES sales_associates(associate_id),
    contact_date      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    contact_method    VARCHAR(20) CHECK (contact_method IN
                            ('Call','Email','Text','In-Person','Other')),
    notes             TEXT,
    outcome           VARCHAR(50),
    next_follow_up_date DATE
);

CREATE TABLE test_drives (
    test_drive_id   SERIAL PRIMARY KEY,
    lead_id         INT REFERENCES leads(lead_id) ON DELETE CASCADE,
    associate_id    INT REFERENCES sales_associates(associate_id),
    vehicle_desc    VARCHAR(100),
    scheduled_date  TIMESTAMP,
    completed       BOOLEAN DEFAULT FALSE,
    feedback        TEXT
);

CREATE TABLE deals (
    deal_id         SERIAL PRIMARY KEY,
    lead_id         INT REFERENCES leads(lead_id) ON DELETE CASCADE,
    associate_id    INT REFERENCES sales_associates(associate_id),
    vehicle_make    VARCHAR(50),
    vehicle_model   VARCHAR(50),
    vehicle_year    INT,
    vin             VARCHAR(17),
    sale_price      NUMERIC(10,2),
    trade_in_value  NUMERIC(10,2),
    financing_type  VARCHAR(20) CHECK (financing_type IN ('Cash','Loan','Lease')),
    deal_status     VARCHAR(20) NOT NULL DEFAULT 'Pending' CHECK (deal_status IN
                        ('Pending','Closed','Cancelled')),
    close_date      DATE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_leads_associate   ON leads(assigned_associate_id);
CREATE INDEX idx_leads_status      ON leads(status);
CREATE INDEX idx_followups_lead    ON follow_ups(lead_id);
CREATE INDEX idx_followups_next    ON follow_ups(next_follow_up_date);
CREATE INDEX idx_deals_associate   ON deals(associate_id);
CREATE INDEX idx_deals_lead        ON deals(lead_id);
CREATE INDEX idx_deals_status      ON deals(deal_status);

CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_leads_updated_at
BEFORE UPDATE ON leads
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
