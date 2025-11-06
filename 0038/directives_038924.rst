.. file-id: 38924
.. generated: 2025-11-06T03:45:08.080627Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 240px
.. code-block:: bash

    echo hello
.. figure:: /images/fig_76.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 50%
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_45.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 9

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: yaml

    key: value
.. figure:: /images/fig_46.png
    :align: right
    :width: 75%

    Sample caption.
.. figure:: /images/fig_36.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.

.. separator: 8

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. figure:: /images/fig_40.png
    :align: left
    :width: 240px

    Test only.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_29.png
    :align: right
    :width: 240px

    Performance case.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 120px
.. figure:: /images/fig_99.png
    :align: center
    :width: 75%

    Test only.

.. separator: 10

.. code-block:: json

