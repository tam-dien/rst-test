.. file-id: 50224
.. generated: 2025-11-06T03:45:10.151261Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. figure:: /images/fig_27.png
    :align: center
    :width: 120px

    Test only.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_66.png
    :align: left
    :width: 50%

    Test only.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: yaml

    key: value

.. separator: 4

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 240px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: python

    print('hello')

.. separator: 7

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: json

    { "k": "v" }

.. separator: 9

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
