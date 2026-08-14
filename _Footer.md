### ** Time synchronisation:**

To provide a consistent ordering of events across distributed
components, the system uses Hybrid Logical Clocks (HLC). Each
SenseGate generates timestamps containing a physical and logical
component. The backend processes these timestamps and uses them
when handling gate state changes.

This approach allows events from different devices to be ordered
even when their physical clocks are not perfectly synchronized.


### **Testing strategy:**
The system is tested on multiple levels, including backend
integration tests and Playwright-based end-to-end tests. E2E tests
simulate SenseGate uplinks and verify that changes propagate through
the backend and are reflected in the frontend.