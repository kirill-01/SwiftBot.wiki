# SWIFT.bot - Automated trading system for cryptocurrency exchanges written in C++

### [[Installation]] / [[Build from sources]] / [Supported exchanges](Exchanges-list) / [[Security recommendations]]

* Designed to run on a dedicated server
* System security and anonymity are completely in your hands
* The system was designed and developed for the fastest possible interaction with exchanges
* Microservices architecture allows you to scale the system, run it on several independent servers and is maximally fault-tolerant
* Targets arbitrage trading
* Provides a unified API (WebSocket, Rest, Webhooks) for working with all supported exchanges, allowing you to integrate **SWIFT.bot** into your own project.
* Fully independent and isolated
* For developers and integrators - requires skills and knowledge in programming and system administration
* The security of your funds depends entirely on the correctness of the security settings of exchange accounts
* Asynchronous system of calls to API methods of exchanges
* Optimized networking subsystem
* Has android application for system management and constant monitoring


## Documentation
* [API](Documentation)
  * [Exchange RPC](API#exchanges-RPC)
    * Trading
      * Get order information
      * Create new order
      * Cancel active order
      * Get active orders list
      * Get trade history
      * Get trading fee
    * Finances
      * Get balances
      * Get deposits history
      * Get deposit address
      * Get withdraws history
      * Create new withdrawal
    * Public
      * Get currencies
      * Get markets
      * Get orderbooks
  * System RPC
    * Service
      * Execute command on host
      * Send android notification
      * Add android user tag
      * Add exchange API method status
      * Get exchange API states and stats
    * Logger
      * Get latest logs and errors records
      * Add error record
      * Add log record
    * Balances
      * Get balances information
      * Get balances history
    * Orders
      * Get active orders
      * Get orders history
      * Get trading summary
    * Orderbooks
      * Get records
    * Modules
      * Get status
      * Commands
        * Start module
        * Pause module
        * Restart module
  * Events topics
    * Balances events
    * Orders events
    * System events
  * System topics
  * Watchdog
  * Logger topics
    * Logs
      * Errors
      * Orderbooks

