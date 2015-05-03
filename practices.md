# practices

- my mainly used [environment](my-environment),

- [ ] my main principles
  - keep it simple, reduce to the max
  - use "automation/scripting" for regular operations to avoid manually done mistakes
  - assure that all "automation" operations can be done or undone manually
  - assure "long term" compatibility
  - assure consistency by using hashes (sha256sum, md5sum, ...)

- [ ] my main decisions
  - focus on bash and python
  - backup related
    - focus on bash
      - use rsync and cp (-l for hardlinks !)
      - use bash script "around" to avoid mistakes by chance
  - archive related

- [ ] my main procedures
  - script "snapshot.sh"
