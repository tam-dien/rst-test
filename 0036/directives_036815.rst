.. file-id: 36815
.. generated: 2025-11-06T03:45:07.711627Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 240px
.. figure:: /images/fig_41.png
    :align: left
    :width: 120px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_87.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 480px
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/fig_58.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value

.. separator: 6

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 240px

.. separator: 10

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 50%
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 4

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 2

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
