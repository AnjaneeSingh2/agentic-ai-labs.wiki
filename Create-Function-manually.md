<img width="954" height="452" alt="image" src="https://github.com/user-attachments/assets/31673fa6-3eaf-4bb9-9726-e2a185918445" />
<img width="770" height="384" alt="image" src="https://github.com/user-attachments/assets/0a5a511b-c2f8-47f3-8311-2d27ea0f6a5c" />
<img width="757" height="391" alt="image" src="https://github.com/user-attachments/assets/6abe4149-48ca-4303-87df-2e155ffd140e" />
<img width="748" height="317" alt="image" src="https://github.com/user-attachments/assets/d6b76ea1-2018-44c9-b9d5-ade57b8eb745" />
<img width="655" height="244" alt="image" src="https://github.com/user-attachments/assets/dc049394-9aa9-400e-9a33-d9d8f36c58eb" />

Create, deploy, and invoke your function

<img width="590" height="251" alt="image" src="https://github.com/user-attachments/assets/875c2ac5-8add-4bbd-8ea8-9536c11b3437" />
<img width="430" height="234" alt="image" src="https://github.com/user-attachments/assets/1af9a47f-20e9-4540-82be-6659004205b9" />

Function is created let's schedule it.

<img width="716" height="429" alt="image" src="https://github.com/user-attachments/assets/c54df796-74af-401c-b5a8-5d822795c40f" />

Scheduling to run every 15 min.

<img width="748" height="482" alt="image" src="https://github.com/user-attachments/assets/08e5517d-c28e-4344-b957-6d7caab82532" />

Found it — the issue is that any cron expression that fires more than once per hour gets rejected, even */30 or 0,30 (both mean "twice per hour"). The system requires the cron to resolve to exactly one firing per hour — a single minute value, not a list or step value.

So to hit a 15-minute cadence, you need four separate schedules, each firing once per hour at a different fixed minute:

<img width="521" height="172" alt="image" src="https://github.com/user-attachments/assets/0ecb85fa-7657-4b5b-86a2-f12a8a552713" />
<img width="803" height="408" alt="image" src="https://github.com/user-attachments/assets/f8ba5f46-c665-4c74-b292-ff2f60386968" />

