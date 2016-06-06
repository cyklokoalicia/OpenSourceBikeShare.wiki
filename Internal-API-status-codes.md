## RENT
* OK
* 100 - over limit - 0 allowed
* 101 - over limit - 1 allowed
* 102 - over limit - 1+ allowed
* 110 - out of stack
* 120 - bike already rented by user
* 121 - bike already rented by other user
* 130 - below required credit

## RETURN
* OK (same as 1)
* 100 - no rented bikes
* 101 - multiple bikes rented, not possible to return (QR code only)
* 102 - this bike not rented, but other (SMS only)
* 103 - no such bike rented (FORCERETURN only)

## CHECKBIKE
* 100 - bike does not exist

## CHECKSTAND
* 100 - stand does not exist

## WHERE 
* 100 - bike at stand
* 101 - bike rented by user X

## LISTBIKES
* OK
* 100 - stand empty

## DELNOTE
* OK
* 100 - note does not exist

## CREDIT
* OK (remaining credit notification)



## Notifications
* 10 - out of stack
* 20 - note added