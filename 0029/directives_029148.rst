.. file-id: 29148
.. generated: 2025-11-06T03:45:06.258458Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value

.. separator: 10

.. code-block:: yaml

    key: value
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 75%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. figure:: /images/fig_50.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 480px
.. admonition:: Note

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 75%

.. separator: 7

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_39.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_94.png
    :align: left
    :width: 120px

    Performance case.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_59.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value

.. separator: 1

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.

.. separator: 7

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_14.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

