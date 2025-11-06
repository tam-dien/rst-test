.. file-id: 16138
.. generated: 2025-11-06T03:45:03.880693Z

Directive Stress Suite
======================

.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 10

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_45.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_39.png
    :align: left
    :width: 120px

    Test only.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/fig_23.png
    :align: right
    :width: 240px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 240px
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_23.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_23.png
    :align: right
    :width: 480px

    Test only.

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_39.png
    :align: right
    :width: 50%

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_11.png
    :align: left
    :width: 480px

    Test only.

.. separator: 5

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello

.. separator: 1

.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: python

    print('hello')
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. note::
