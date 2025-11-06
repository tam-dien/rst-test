.. file-id: 56626
.. generated: 2025-11-06T03:45:11.326670Z

Directive Stress Suite
======================

.. figure:: /images/fig_89.png
    :align: center
    :width: 75%

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: yaml

    key: value

.. separator: 5

.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: text

    console.log("hello")
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_73.png
    :align: center
    :width: 240px

    Caption with *emphasis*.

.. separator: 10

.. code-block:: bash

    echo hello

.. separator: 2

.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_34.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 10

.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello

.. separator: 4

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_25.png
    :align: left
    :width: 75%

    Sample caption.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

