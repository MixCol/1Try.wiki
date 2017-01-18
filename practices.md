## **principles**
  - keep it simple and **understandible**
  - to avoid manually done **mistakes** by accident
  - to assure **convenience** that it will and can be done regular
  - avoid automation to stay **conscious** about your actions and their implications 
  - assure that the operations can be done or undone manually (cli, bash, ...)
  - assure **long term** compatibility 
  - assure **consistency** by using hashes (sha1sum, sha256sum, ...)
  - assure **privacy** by encoding with crypto
  - assure **authenticity** by signing

## **decisions**
  - focus on long time available environment with bash and python
  - use "scripting" to **simplify** the regular but manual operations
    - by bash or python script
  - use only standard __operations__ available in bash
  - backup related
    - focus on bash available commands
      - use rsync and cp (-l for hardlinks !)
      - assume that target is yet encrypted
      - use bash script "around" to avoid mistakes by chance
  - archive related
      - additional layer of encryption and **optional** signing
        - use pgp, tar and hashes 
      - signing will probably unwished leak information by authenticity!
      - but archives will probably moved to devices ortargets with different level of protection

## **methods**
  - manual operations
  - script "snapshot.sh"

## my mainly used [environment](my-environment),
