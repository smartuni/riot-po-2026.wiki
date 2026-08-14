### ** Time synchronisation:**
##### Risks and Technical Debt

| Risk | Consequence | Possible improvement |
| --- | --- | --- |
| Device timestamps are trusted | Incorrect device HLC values may influence ordering. | Validate remote timestamp drift and reject impossible values. |
| Limited real-environment validation | Behavior under real LoRaWAN delay and device drift is not fully proven. | Run end-to-end tests with multiple physical devices. 


### **Testing strategy:**
The system is tested on multiple levels, including backend
integration tests and Playwright-based end-to-end tests. E2E tests
simulate SenseGate uplinks and verify that changes propagate through
the backend and are reflected in the frontend.