```mermaid
C4Context
    title PSP

    Person(trader, "Trader", "Platform trader")
    Person(merchant, "Merchant", "Platform merchant")
    Person(teamlead, "Teamlead", "Platform teamlead")
    Person(admin, "Admin", "Platform admin")

    System(platform, "PSP Platfotm", "Traffic routing platform")

    System_Ext(merchant_platform, "Merchant Platform", "External marchant API source")
    System_Ext(provider_platform, "Provider Platform", "External fallback provider")
    
    Rel(merchant, platform, "Configures integration")
    Rel(merchant_platform, platform, "Sends traffic", "REST/API")
    Rel(trader, platform, "Processes traffic")
    Rel(teamlead, platform, "Leads teams to platform")
    Rel(admin, platform, "Administers platform")
    Rel(platform, provider_platform, "Proxies traffic", "REST/API")