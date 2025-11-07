# Merge-two-sorted-lists
class ListNode(object):     def __init__(self,v=0,n=None): self.val=v; self.next=n  class Solution(object):     def mergeTwoLists(self,l1,l2):         d=t=ListNode()         while l1 and l2:             if l1.val&lt;l2.val: t.next,l1=l1,l1.next             else: t.next,l2=l2,l2.next             t=t.next         t.next=l1 or l2         return d.next
