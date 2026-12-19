# SSH Troubleshooting

## Introduction

Common SSH problems and troubleshooting methods.

## Check SSH Connectivity

```bash
ssh -v user@server
```

## Check SSH Service

```bash
systemctl status sshd
```

## Check Listening Ports

```bash
ss -tlnp
```

## Conclusion

These commands help diagnose common SSH problems.